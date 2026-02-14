# Design Document: AutoCreator AI Platform

## Overview

The AutoCreator AI Platform is a cloud-based, end-to-end content automation system that transforms a single topic input into professionally produced, multi-platform published video content. The architecture follows a microservices pattern orchestrated by n8n workflows, integrating external AI services (OpenAI), media processing libraries (MoviePy, FFmpeg), cloud storage (AWS S3), and social media platform APIs.

The system is designed for scalability, reliability, and maintainability, with clear separation between the user interface (Streamlit), workflow orchestration (n8n), content generation services (Python microservices), and external integrations. Each workflow step is independently deployable, testable, and recoverable, ensuring robust operation even when individual components fail.

## Architecture

### High-Level Architecture

```mermaid
graph TB
    User[User] --> Dashboard[Streamlit Dashboard]
    Dashboard --> Auth[Authentication Service]
    Dashboard --> WorkflowAPI[Workflow API]
    
    WorkflowAPI --> N8N[n8n Orchestrator]
    
    N8N --> ScriptGen[Script Generation Service]
    N8N --> VoiceGen[Voice Generation Service]
    N8N --> VideoGen[Video Generation Service]
    N8N --> ThumbGen[Thumbnail Generation Service]
    N8N --> MetaGen[Metadata Generation Service]
    N8N --> Publisher[Publishing Service]
    
    ScriptGen --> OpenAI[OpenAI API]
    VoiceGen --> TTS[Text-to-Speech API]
    VideoGen --> MediaLib[MoviePy/FFmpeg]
    ThumbGen --> ImageGen[Image Generation API]
    MetaGen --> OpenAI
    
    Publisher --> YouTube[YouTube API]
    Publisher --> Instagram[Instagram API]
    Publisher --> LinkedIn[LinkedIn API]
    Publisher --> TikTok[TikTok API]
    
    ScriptGen --> S3[AWS S3 Storage]
    VoiceGen --> S3
    VideoGen --> S3
    ThumbGen --> S3
    MetaGen --> S3
    
    N8N --> DB[(PostgreSQL)]
    WorkflowAPI --> DB
```

### Component Layers

1. **Presentation Layer**: Streamlit web interface for user interaction
2. **API Layer**: RESTful API for workflow management and status queries
3. **Orchestration Layer**: n8n workflows coordinating all automation steps
4. **Service Layer**: Independent Python microservices for content generation
5. **Integration Layer**: Adapters for external APIs (OpenAI, social media platforms)
6. **Storage Layer**: AWS S3 for asset storage, PostgreSQL for workflow metadata
7. **Infrastructure Layer**: AWS EC2 for compute, CloudWatch for monitoring

### Design Principles

- **Separation of Concerns**: Each service handles one specific content generation task
- **Idempotency**: All operations can be safely retried without side effects
- **Fail-Fast**: Errors are detected early and propagated clearly
- **Observability**: Comprehensive logging and monitoring at every step
- **Scalability**: Stateless services that can scale horizontally
- **Security**: Encryption at rest and in transit, secure credential management

## Components and Interfaces

### 1. Streamlit Dashboard (Frontend)

**Responsibility**: Provide user interface for topic submission, workflow monitoring, and asset management.

**Key Components**:
- `TopicInputForm`: Accepts topic text and workflow configuration
- `WorkflowMonitor`: Displays real-time workflow status and progress
- `AssetViewer`: Shows generated content (scripts, videos, thumbnails)
- `CredentialManager`: Secure interface for API credential configuration
- `ErrorDisplay`: User-friendly error messages and troubleshooting guidance

**Interface**:
```python
class DashboardAPI:
    def submit_topic(user_id: str, topic: str, config: WorkflowConfig) -> WorkflowID
    def get_workflow_status(workflow_id: WorkflowID) -> WorkflowStatus
    def list_workflows(user_id: str, filters: WorkflowFilters) -> List[WorkflowSummary]
    def get_asset(workflow_id: WorkflowID, asset_type: AssetType) -> AssetURL
    def retry_workflow(workflow_id: WorkflowID, from_step: WorkflowStep) -> WorkflowID
    def save_credentials(user_id: str, platform: Platform, credentials: EncryptedCredentials) -> bool
```

### 2. Workflow API (Backend)

**Responsibility**: Manage workflow lifecycle, coordinate with n8n, and provide status information.

**Key Components**:
- `WorkflowController`: Handles workflow creation and management requests
- `StatusTracker`: Monitors workflow progress and updates database
- `AssetManager`: Generates pre-signed URLs for asset access
- `NotificationService`: Sends user notifications for workflow events

**Interface**:
```python
class WorkflowService:
    def create_workflow(user_id: str, topic: str, config: WorkflowConfig) -> Workflow
    def trigger_n8n_workflow(workflow: Workflow) -> N8NExecutionID
    def update_workflow_status(workflow_id: WorkflowID, step: WorkflowStep, status: StepStatus) -> None
    def get_workflow_details(workflow_id: WorkflowID) -> WorkflowDetails
    def mark_workflow_failed(workflow_id: WorkflowID, error: ErrorDetails) -> None
```

### 3. n8n Orchestrator

**Responsibility**: Coordinate execution of all content generation steps in correct sequence.

**Workflow Steps**:
1. Receive workflow trigger with topic and configuration
2. Call Script Generation Service
3. Call Voice Generation Service (depends on step 2)
4. Call Video Generation Service (depends on step 3)
5. Parallel execution:
   - Call Thumbnail Generation Service (depends on step 4)
   - Call Metadata Generation Service (depends on step 2)
6. Call Publishing Service (depends on steps 4, 5)
7. Update workflow status to "Completed"

**Error Handling**:
- Each step has retry logic (3 attempts with exponential backoff)
- Failed steps halt workflow and trigger error notification
- Workflow state persisted after each step for recovery

**Interface** (n8n webhook endpoints):
```
POST /webhook/workflow/start
POST /webhook/workflow/step-complete
POST /webhook/workflow/step-failed
```

### 4. Script Generation Service

**Responsibility**: Generate structured video scripts from topic input using OpenAI API.

**Key Components**:
- `PromptBuilder`: Constructs optimized prompts for script generation
- `OpenAIClient`: Handles API communication with retry logic
- `ScriptValidator`: Ensures generated scripts meet quality standards
- `ScriptFormatter`: Structures script into introduction, body, conclusion

**Interface**:
```python
class ScriptGenerationService:
    def generate_script(topic: str, target_duration: int, style: ContentStyle) -> Script
    def validate_script(script: Script) -> ValidationResult
    def save_script(workflow_id: WorkflowID, script: Script) -> S3URL
```

**Script Structure**:
```python
@dataclass
class Script:
    workflow_id: WorkflowID
    introduction: str
    body: List[str]  # List of paragraphs
    conclusion: str
    word_count: int
    estimated_duration: int  # seconds
    keywords: List[str]
```

### 5. Voice Generation Service

**Responsibility**: Convert script text to natural-sounding audio using text-to-speech API.

**Key Components**:
- `TTSClient`: Interfaces with text-to-speech service (e.g., ElevenLabs, Google TTS)
- `AudioProcessor`: Normalizes audio levels and applies effects
- `AudioValidator`: Checks audio quality and duration
- `VoiceConfigManager`: Manages voice selection and characteristics

**Interface**:
```python
class VoiceGenerationService:
    def generate_voiceover(script: Script, voice_config: VoiceConfig) -> AudioFile
    def validate_audio(audio: AudioFile, expected_duration: int) -> ValidationResult
    def save_audio(workflow_id: WorkflowID, audio: AudioFile) -> S3URL
```

**Voice Configuration**:
```python
@dataclass
class VoiceConfig:
    voice_id: str  # Identifier for specific voice
    gender: str  # "male" or "female"
    accent: str  # "american", "british", etc.
    speed: float  # 0.8 to 1.2
    pitch: float  # -10 to +10
```

### 6. Video Generation Service

**Responsibility**: Assemble video from voiceover, stock footage, and visual elements.

**Key Components**:
- `FootageSelector`: Selects relevant stock footage based on script content
- `VideoComposer`: Synchronizes visuals with audio timeline
- `TransitionEngine`: Applies professional transitions between clips
- `VideoRenderer`: Encodes final video using FFmpeg
- `QualityValidator`: Ensures video meets technical specifications

**Interface**:
```python
class VideoGenerationService:
    def generate_video(script: Script, audio: AudioFile, style: VideoStyle) -> VideoFile
    def select_footage(script: Script) -> List[FootageClip]
    def compose_video(audio: AudioFile, footage: List[FootageClip]) -> VideoComposition
    def render_video(composition: VideoComposition) -> VideoFile
    def validate_video(video: VideoFile) -> ValidationResult
    def save_video(workflow_id: WorkflowID, video: VideoFile) -> S3URL
```

**Video Specifications**:
- Resolution: 1920x1080 (1080p)
- Frame Rate: 30 fps
- Codec: H.264
- Bitrate: 5000 kbps (variable)
- Format: MP4

### 7. Thumbnail Generation Service

**Responsibility**: Create eye-catching thumbnail images optimized for click-through rates.

**Key Components**:
- `ThumbnailDesigner`: Generates thumbnail layouts using AI image generation
- `TextOverlayEngine`: Adds compelling text to thumbnails
- `ColorOptimizer`: Applies high-contrast color schemes
- `VariantGenerator`: Creates multiple thumbnail options
- `CTRPredictor`: Scores thumbnails based on predicted click-through rate

**Interface**:
```python
class ThumbnailGenerationService:
    def generate_thumbnails(script: Script, video: VideoFile, count: int = 3) -> List[ThumbnailFile]
    def add_text_overlay(thumbnail: ThumbnailFile, text: str) -> ThumbnailFile
    def score_thumbnail(thumbnail: ThumbnailFile) -> float
    def select_best_thumbnail(thumbnails: List[ThumbnailFile]) -> ThumbnailFile
    def save_thumbnail(workflow_id: WorkflowID, thumbnail: ThumbnailFile) -> S3URL
```

**Thumbnail Specifications**:
- Resolution: 1280x720 pixels
- Format: JPEG or PNG
- File Size: < 2MB
- Text: Readable at small sizes, high contrast

### 8. Metadata Generation Service

**Responsibility**: Generate SEO-optimized titles, descriptions, and tags for each platform.

**Key Components**:
- `TitleGenerator`: Creates compelling, keyword-rich titles
- `DescriptionGenerator`: Writes detailed, SEO-optimized descriptions
- `TagExtractor`: Identifies relevant keywords and hashtags
- `PlatformAdapter`: Customizes metadata for each platform's requirements
- `SEOOptimizer`: Ensures metadata follows best practices

**Interface**:
```python
class MetadataGenerationService:
    def generate_metadata(script: Script, platforms: List[Platform]) -> Dict[Platform, Metadata]
    def generate_title(script: Script, platform: Platform) -> str
    def generate_description(script: Script, platform: Platform) -> str
    def generate_tags(script: Script, platform: Platform) -> List[str]
    def validate_metadata(metadata: Metadata, platform: Platform) -> ValidationResult
    def save_metadata(workflow_id: WorkflowID, metadata: Dict[Platform, Metadata]) -> S3URL
```

**Metadata Structure**:
```python
@dataclass
class Metadata:
    title: str  # 40-70 characters
    description: str  # 150-5000 characters
    tags: List[str]  # 10-30 tags
    category: str  # Platform-specific category
    hashtags: List[str]  # For Instagram, TikTok
    custom_fields: Dict[str, str]  # Platform-specific fields
```

### 9. Publishing Service

**Responsibility**: Upload content to multiple social media platforms using their APIs.

**Key Components**:
- `PlatformAuthenticator`: Manages OAuth tokens and API credentials
- `YouTubePublisher`: Handles YouTube API uploads
- `InstagramPublisher`: Handles Instagram API uploads
- `LinkedInPublisher`: Handles LinkedIn API uploads
- `TikTokPublisher`: Handles TikTok API uploads
- `SchedulingManager`: Manages scheduled publish times
- `PublishValidator`: Verifies successful uploads

**Interface**:
```python
class PublishingService:
    def publish_to_platforms(
        workflow_id: WorkflowID,
        video: VideoFile,
        thumbnail: ThumbnailFile,
        metadata: Dict[Platform, Metadata],
        platforms: List[Platform],
        schedule: Optional[PublishSchedule]
    ) -> Dict[Platform, PublishResult]
    
    def publish_to_youtube(video: VideoFile, thumbnail: ThumbnailFile, metadata: Metadata) -> YouTubeURL
    def publish_to_instagram(video: VideoFile, metadata: Metadata) -> InstagramURL
    def publish_to_linkedin(video: VideoFile, metadata: Metadata) -> LinkedInURL
    def publish_to_tiktok(video: VideoFile, metadata: Metadata) -> TikTokURL
    def verify_publish(platform: Platform, publish_id: str) -> PublishStatus
```

**Platform-Specific Adaptations**:
- **YouTube**: Full video upload with thumbnail, supports scheduling
- **Instagram**: Video format conversion (9:16 for Reels, 1:1 for Feed), 60s limit for Reels
- **LinkedIn**: Professional tone in metadata, native video upload
- **TikTok**: Vertical video format (9:16), hashtag optimization

### 10. Authentication Service

**Responsibility**: Manage user authentication, authorization, and session management.

**Key Components**:
- `UserAuthenticator`: Handles login/logout operations
- `SessionManager`: Manages user sessions and tokens
- `RoleManager`: Implements role-based access control
- `CredentialEncryptor`: Encrypts and decrypts API credentials

**Interface**:
```python
class AuthenticationService:
    def authenticate_user(username: str, password: str) -> AuthToken
    def validate_token(token: AuthToken) -> UserID
    def create_session(user_id: UserID) -> SessionToken
    def invalidate_session(session_token: SessionToken) -> None
    def check_permission(user_id: UserID, resource: Resource, action: Action) -> bool
    def encrypt_credentials(credentials: PlatformCredentials) -> EncryptedCredentials
    def decrypt_credentials(encrypted: EncryptedCredentials) -> PlatformCredentials
```

### 11. Storage Service (AWS S3)

**Responsibility**: Store and retrieve all generated assets securely.

**Storage Structure**:
```
s3://autocreator-assets/
├── workflows/
│   ├── {workflow_id}/
│   │   ├── script.json
│   │   ├── voiceover.mp3
│   │   ├── video.mp4
│   │   ├── thumbnail.jpg
│   │   ├── metadata.json
│   │   └── logs/
│   │       └── workflow.log
```

**Interface**:
```python
class StorageService:
    def upload_asset(workflow_id: WorkflowID, asset_type: AssetType, file: bytes) -> S3URL
    def download_asset(s3_url: S3URL) -> bytes
    def generate_presigned_url(s3_url: S3URL, expiration: int = 86400) -> str
    def delete_workflow_assets(workflow_id: WorkflowID) -> None
    def list_workflow_assets(workflow_id: WorkflowID) -> List[AssetInfo]
```

## Data Models

### Core Domain Models

```python
from dataclasses import dataclass
from datetime import datetime
from enum import Enum
from typing import List, Dict, Optional

class WorkflowStatus(Enum):
    PENDING = "pending"
    IN_PROGRESS = "in_progress"
    COMPLETED = "completed"
    FAILED = "failed"
    CANCELLED = "cancelled"

class WorkflowStep(Enum):
    SCRIPT_GENERATION = "script_generation"
    VOICE_GENERATION = "voice_generation"
    VIDEO_GENERATION = "video_generation"
    THUMBNAIL_GENERATION = "thumbnail_generation"
    METADATA_GENERATION = "metadata_generation"
    PUBLISHING = "publishing"

class StepStatus(Enum):
    NOT_STARTED = "not_started"
    IN_PROGRESS = "in_progress"
    COMPLETED = "completed"
    FAILED = "failed"

class Platform(Enum):
    YOUTUBE = "youtube"
    INSTAGRAM = "instagram"
    LINKEDIN = "linkedin"
    TIKTOK = "tiktok"

@dataclass
class Workflow:
    workflow_id: str
    user_id: str
    topic: str
    status: WorkflowStatus
    created_at: datetime
    updated_at: datetime
    config: 'WorkflowConfig'
    steps: Dict[WorkflowStep, StepStatus]
    assets: Dict[str, str]  # asset_type -> S3 URL
    error: Optional['ErrorDetails']
    n8n_execution_id: Optional[str]

@dataclass
class WorkflowConfig:
    target_platforms: List[Platform]
    video_duration: int  # Target duration in seconds
    content_style: str  # "educational", "entertainment", "professional"
    voice_config: 'VoiceConfig'
    publish_schedule: Optional['PublishSchedule']

@dataclass
class PublishSchedule:
    scheduled_time: datetime
    timezone: str
    platforms: Dict[Platform, datetime]  # Platform-specific times

@dataclass
class ErrorDetails:
    step: WorkflowStep
    error_code: str
    error_message: str
    timestamp: datetime
    retry_count: int
    stack_trace: Optional[str]

@dataclass
class WorkflowSummary:
    workflow_id: str
    topic: str
    status: WorkflowStatus
    created_at: datetime
    current_step: Optional[WorkflowStep]
    progress_percentage: int

@dataclass
class AssetInfo:
    asset_type: str
    s3_url: str
    file_size: int
    created_at: datetime
    presigned_url: Optional[str]

@dataclass
class PublishResult:
    platform: Platform
    success: bool
    published_url: Optional[str]
    error: Optional[str]
    published_at: Optional[datetime]
```

### Database Schema (PostgreSQL)

```sql
-- Users table
CREATE TABLE users (
    user_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    username VARCHAR(255) UNIQUE NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    role VARCHAR(50) NOT NULL DEFAULT 'creator',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Workflows table
CREATE TABLE workflows (
    workflow_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(user_id),
    topic TEXT NOT NULL,
    status VARCHAR(50) NOT NULL,
    config JSONB NOT NULL,
    steps JSONB NOT NULL,
    assets JSONB,
    error JSONB,
    n8n_execution_id VARCHAR(255),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_user_workflows (user_id, created_at DESC),
    INDEX idx_workflow_status (status, created_at DESC)
);

-- Platform credentials table (encrypted)
CREATE TABLE platform_credentials (
    credential_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(user_id),
    platform VARCHAR(50) NOT NULL,
    encrypted_credentials BYTEA NOT NULL,
    is_valid BOOLEAN DEFAULT true,
    last_validated TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(user_id, platform)
);

-- Workflow logs table
CREATE TABLE workflow_logs (
    log_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    workflow_id UUID NOT NULL REFERENCES workflows(workflow_id),
    step VARCHAR(50) NOT NULL,
    level VARCHAR(20) NOT NULL,
    message TEXT NOT NULL,
    metadata JSONB,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_workflow_logs (workflow_id, created_at DESC)
);

-- Published content table
CREATE TABLE published_content (
    publish_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    workflow_id UUID NOT NULL REFERENCES workflows(workflow_id),
    platform VARCHAR(50) NOT NULL,
    published_url TEXT,
    published_at TIMESTAMP,
    metadata JSONB,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```


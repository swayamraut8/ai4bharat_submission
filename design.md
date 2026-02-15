# Design Document: Content Moderation Scanner

## Overview

The Content Moderation Scanner is a serverless web application built on AWS that analyzes user-uploaded videos and images for potential social media policy violations. The system uses a combination of AWS AI services (Rekognition, Transcribe, Bedrock) to detect violations across multiple platforms (X/Twitter, Instagram, YouTube, Facebook, TikTok) and provides detailed, actionable feedback with severity classifications.

The architecture follows a decoupled, event-driven design where file uploads trigger asynchronous analysis workflows. Results are stored and made available to users through a responsive web interface. The system prioritizes security, privacy, and scalability while maintaining fast response times for content analysis.

## Architecture

### High-Level Architecture

```mermaid
graph TB
    User[User Browser] --> WebUI[Web Interface - S3/CloudFront]
    WebUI --> API[API Gateway]
    API --> Upload[Upload Lambda]
    API --> Results[Results Lambda]
    
    Upload --> S3[S3 Bucket - Encrypted]
    Upload --> Queue[SQS Queue]
    
    Queue --> Analyzer[Analysis Lambda]
    Analyzer --> Rekognition[AWS Rekognition]
    Analyzer --> Transcribe[AWS Transcribe]
    Analyzer --> Bedrock[AWS Bedrock]
    
    Analyzer --> DDB[(DynamoDB)]
    Results --> DDB
    
    Analyzer --> S3
    
    Scheduler[EventBridge Scheduler] --> Cleanup[Cleanup Lambda]
    Cleanup --> S3
    Cleanup --> DDB
```

### Component Architecture

The system consists of the following major components:

1. **Frontend Layer**: Static web application (React/Vue) hosted on S3 with CloudFront CDN
2. **API Layer**: API Gateway with Lambda functions for upload and results retrieval
3. **Processing Layer**: Asynchronous analysis pipeline using SQS and Lambda
4. **AI Services Layer**: AWS Rekognition, Transcribe, and Bedrock for content analysis
5. **Storage Layer**: S3 for media files, DynamoDB for metadata and results
6. **Cleanup Layer**: EventBridge-triggered Lambda for automatic content deletion

### Data Flow

1. User uploads media file through web interface
2. Upload Lambda generates presigned S3 URL and returns upload ID
3. Client uploads file directly to S3 using presigned URL
4. S3 event triggers message to SQS queue
5. Analysis Lambda processes queue message, invoking AI services
6. Analysis results are stored in DynamoDB with violation details
7. User polls Results Lambda to retrieve analysis status and results
8. EventBridge triggers cleanup after 24 hours to delete files and results

## Components and Interfaces

### Frontend Component (Web_Interface)

**Technology**: React with TypeScript, hosted on S3 + CloudFront

**Responsibilities**:
- Provide drag-and-drop file upload interface
- Display upload progress and analysis status
- Render violation reports with visual markers
- Allow platform selection for targeted analysis

**Key Interfaces**:
```typescript
interface UploadRequest {
  fileName: string;
  fileSize: number;
  fileType: string;
  selectedPlatforms?: string[];
}

interface UploadResponse {
  uploadId: string;
  presignedUrl: string;
  expiresAt: number;
}

interface AnalysisResult {
  uploadId: string;
  status: 'pending' | 'processing' | 'completed' | 'failed';
  mediaType: 'image' | 'video';
  violations: Violation[];
  processedAt?: number;
  error?: string;
}

interface Violation {
  id: string;
  type: string;
  severity: 'critical' | 'warning' | 'info';
  platforms: string[];
  description: string;
  recommendation: string;
  location: VideoLocation | ImageLocation;
  confidence: number;
}

interface VideoLocation {
  startTime: number;
  endTime: number;
}

interface ImageLocation {
  boundingBox?: {
    left: number;
    top: number;
    width: number;
    height: number;
  };
}
```

### Upload Handler (Upload_Lambda)

**Technology**: AWS Lambda (Node.js or Python)

**Responsibilities**:
- Validate file metadata (size, type)
- Generate unique upload IDs
- Create presigned S3 URLs for direct upload
- Initialize DynamoDB record with upload metadata
- Enqueue analysis job

**Key Functions**:
```typescript
function initiateUpload(request: UploadRequest): UploadResponse
function validateFileMetadata(fileName: string, fileSize: number, fileType: string): ValidationResult
function generateUploadId(): string
function createPresignedUrl(uploadId: string, fileType: string): string
function initializeRecord(uploadId: string, metadata: UploadMetadata): void
```

**S3 Bucket Configuration**:
- Server-side encryption: AES-256 (SSE-S3)
- Lifecycle policy: Delete objects after 24 hours
- CORS configuration: Allow uploads from web interface domain
- Event notifications: Trigger SQS on object creation

### Analysis Orchestrator (Analysis_Lambda)

**Technology**: AWS Lambda (Python with boto3)

**Responsibilities**:
- Coordinate analysis workflow for uploaded content
- Invoke appropriate AI services based on media type
- Aggregate results from multiple AI services
- Apply platform-specific policy rules
- Store violation results in DynamoDB

**Key Functions**:
```python
def process_media(upload_id: str, s3_key: str, media_type: str) -> None
def analyze_image(s3_key: str) -> ImageAnalysisResult
def analyze_video(s3_key: str) -> VideoAnalysisResult
def detect_violations(analysis_result: AnalysisResult, platforms: List[str]) -> List[Violation]
def store_results(upload_id: str, violations: List[Violation]) -> None
```

**Workflow**:
1. Receive SQS message with upload details
2. Determine media type (image vs video)
3. For images: Call Rekognition DetectLabels, DetectModerationLabels, DetectText
4. For videos: Call Rekognition StartContentModeration, Transcribe StartTranscriptionJob
5. Wait for async operations to complete (with polling)
6. Send combined results to Bedrock for contextual analysis
7. Map AI results to platform-specific violations
8. Store violations in DynamoDB
9. Update status to 'completed'

### AI Services Integration

#### AWS Rekognition Integration

**Image Analysis APIs**:
- `DetectModerationLabels`: Detect inappropriate content (violence, nudity, etc.)
- `DetectLabels`: Identify objects, scenes, activities
- `DetectText`: Extract text from images (OCR)
- `DetectFaces`: Analyze facial attributes and emotions

**Video Analysis APIs**:
- `StartContentModeration` / `GetContentModeration`: Detect inappropriate content in videos
- `StartLabelDetection` / `GetLabelDetection`: Identify objects and scenes over time
- `StartTextDetection` / `GetTextDetection`: Extract text from video frames

**Configuration**:
- MinConfidence: 70% for moderation labels
- Async operations: Poll every 5 seconds with max 60 attempts (5 minutes)

#### AWS Transcribe Integration

**API**: `StartTranscriptionJob` / `GetTranscriptionJob`

**Configuration**:
- Language: Auto-detect
- Output format: JSON with timestamps
- Vocabulary filtering: Enable for profanity detection

**Usage**: Extract audio transcription from videos to analyze spoken content for policy violations

#### AWS Bedrock Integration

**Model**: Claude 3 Sonnet or Claude 3.5 Sonnet

**Purpose**: Contextual analysis and policy violation detection

**Prompt Structure**:
```
You are a content moderation expert analyzing media for social media platform policy violations.

Platform Policies:
{platform_policies}

Content Analysis:
- Visual Elements: {rekognition_labels}
- Detected Text: {ocr_text}
- Audio Transcription: {transcription}
- Moderation Flags: {moderation_labels}

Task: Identify specific policy violations for each platform. For each violation, provide:
1. Violation type
2. Severity (critical/warning/info)
3. Affected platforms
4. Explanation
5. Recommendation for resolution
6. Confidence level (0-100)

Return results as JSON array.
```

### Policy Engine (Policy_Engine)

**Implementation**: Configuration-driven policy rules stored in DynamoDB

**Structure**:
```typescript
interface PlatformPolicy {
  platformId: string;
  platformName: string;
  version: string;
  lastUpdated: number;
  categories: PolicyCategory[];
}

interface PolicyCategory {
  categoryId: string;
  name: string;
  description: string;
  rules: PolicyRule[];
}

interface PolicyRule {
  ruleId: string;
  description: string;
  severity: 'critical' | 'warning' | 'info';
  detectionCriteria: {
    rekognitionLabels?: string[];
    textPatterns?: string[];
    audioKeywords?: string[];
    contextualRules?: string;
  };
}
```

**Platform Policies**:

1. **X/Twitter**: Violence, hate speech, adult content, harassment, spam
2. **Instagram**: Nudity, violence, hate speech, bullying, self-harm
3. **YouTube**: Violence, harmful content, hate speech, spam, misleading metadata
4. **Facebook**: Violence, hate speech, nudity, bullying, misinformation
5. **TikTok**: Violence, hate speech, dangerous acts, adult content, harassment

**Policy Storage**: DynamoDB table with platform policies, updated via admin API

### Results Handler (Results_Lambda)

**Technology**: AWS Lambda (Node.js or Python)

**Responsibilities**:
- Retrieve analysis results from DynamoDB
- Return current status and violations
- Handle polling requests from frontend

**Key Functions**:
```typescript
function getAnalysisResults(uploadId: string): AnalysisResult
function getUploadStatus(uploadId: string): UploadStatus
```

**API Endpoint**: `GET /api/results/{uploadId}`

### Cleanup Handler (Cleanup_Lambda)

**Technology**: AWS Lambda (Python)

**Responsibilities**:
- Delete expired media files from S3
- Remove expired records from DynamoDB
- Log cleanup operations

**Trigger**: EventBridge rule running every hour

**Key Functions**:
```python
def cleanup_expired_content() -> CleanupReport
def delete_expired_files(cutoff_time: int) -> int
def delete_expired_records(cutoff_time: int) -> int
```

## Data Models

### DynamoDB Schema

**Table**: `ContentModerationUploads`

**Primary Key**: 
- Partition Key: `uploadId` (String)

**Attributes**:
```typescript
interface UploadRecord {
  uploadId: string;              // Partition key
  userId?: string;               // Optional user identifier
  fileName: string;
  fileSize: number;
  fileType: string;
  mediaType: 'image' | 'video';
  s3Key: string;
  s3Bucket: string;
  status: 'pending' | 'processing' | 'completed' | 'failed';
  selectedPlatforms?: string[];
  uploadedAt: number;            // Unix timestamp
  processedAt?: number;
  expiresAt: number;             // TTL attribute
  violations?: Violation[];
  error?: string;
  analysisMetadata?: {
    rekognitionJobId?: string;
    transcribeJobId?: string;
    processingDuration?: number;
  };
}
```

**GSI**: `ExpiresAtIndex`
- Partition Key: `status` (String)
- Sort Key: `expiresAt` (Number)
- Purpose: Efficient cleanup queries

**TTL**: Enabled on `expiresAt` attribute (automatic deletion after 24 hours)

### S3 Object Structure

**Bucket**: `content-moderation-uploads-{account-id}`

**Key Pattern**: `uploads/{uploadId}/{fileName}`

**Metadata**:
- `x-amz-meta-upload-id`: Upload identifier
- `x-amz-meta-media-type`: image or video
- `x-amz-meta-uploaded-at`: Upload timestamp

**Encryption**: SSE-S3 (AES-256)

**Lifecycle Policy**:
- Delete objects after 24 hours
- Abort incomplete multipart uploads after 1 day


## Correctness Properties

A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.

### Property 1: Valid Format Acceptance

*For any* file upload request with a supported format (MP4, MOV, AVI, WebM for videos; JPEG, PNG, GIF, WebP for images), the Upload_Handler should accept the file and return a successful response.

**Validates: Requirements 1.1, 1.2**

### Property 2: File Size Rejection

*For any* file upload request with size exceeding 500MB, the Upload_Handler should reject the upload and return an error message indicating the size limit.

**Validates: Requirements 1.3**

### Property 3: Unique Upload Identifiers

*For any* set of successful file uploads, all returned upload identifiers should be unique (no duplicates).

**Validates: Requirements 1.4**

### Property 4: Error Message Descriptiveness

*For any* failed upload operation, the system should return an error message that includes the specific failure reason (format, size, network, or server error).

**Validates: Requirements 1.5, 10.1**

### Property 5: Multi-Platform Analysis

*For any* uploaded media file (when no specific platforms are selected), the Content_Scanner should analyze it against all five supported platforms (X/Twitter, Instagram, YouTube, Facebook, TikTok).

**Validates: Requirements 2.1**

### Property 6: Video Analysis Completeness

*For any* video file analysis, the system should invoke both visual analysis (Rekognition) and audio transcription (Transcribe) services.

**Validates: Requirements 2.2**

### Property 7: Image Analysis Completeness

*For any* image file analysis, the system should invoke Rekognition APIs for object detection, text detection, and moderation label detection.

**Validates: Requirements 2.3**

### Property 8: Analysis Error Handling

*For any* analysis operation that fails due to technical errors, the system should log the error details and return a user-facing error message with a retry option.

**Validates: Requirements 2.5**

### Property 9: Violation Severity Validity

*For any* detected violation, the severity level should be exactly one of: 'critical', 'warning', or 'info'.

**Validates: Requirements 3.1**

### Property 10: Video Violation Temporal Data

*For any* violation detected in video content, the violation record should include valid timestamp data (startTime and endTime) where startTime < endTime.

**Validates: Requirements 3.2, 5.3**

### Property 11: Image Violation Spatial Data

*For any* violation detected in image content that has a visual component, the violation record should include valid bounding box coordinates (if applicable) where all values are between 0 and 1.

**Validates: Requirements 3.3, 5.4**

### Property 12: Violation Severity Sorting

*For any* analysis result with multiple violations, the violations should be sorted by severity in the order: critical, warning, info.

**Validates: Requirements 3.4**

### Property 13: Platform-Independent Analysis

*For any* content analyzed against multiple platforms, a violation detected for one platform should not affect whether violations are detected for other platforms (independence property).

**Validates: Requirements 4.2**

### Property 14: Platform Attribution Accuracy

*For any* detected violation, the list of affected platforms should only include platforms whose policies are actually violated by the content.

**Validates: Requirements 4.3**

### Property 15: Platform Selection Filtering

*For any* analysis request with specific platforms selected, the results should only contain violations from those selected platforms.

**Validates: Requirements 4.5**

### Property 16: Violation Report Completeness

*For any* detected violation, the violation report should include all required fields: type, severity, affected platforms, location, explanation, and recommendation.

**Validates: Requirements 5.1, 5.2, 5.5**

### Property 17: File Encryption at Rest

*For any* file uploaded to S3, the object metadata should indicate that server-side encryption (AES-256) is enabled.

**Validates: Requirements 7.1**

### Property 18: Automatic Content Deletion

*For any* uploaded file, the DynamoDB record should have a TTL (expiresAt) set to 24 hours from upload time, and S3 lifecycle policies should delete objects after 24 hours.

**Validates: Requirements 7.3**

### Property 19: Immediate Deletion Completeness

*For any* immediate deletion request, all associated data (S3 objects and DynamoDB records) should be removed within the specified time window.

**Validates: Requirements 7.5**

### Property 20: AI Service Orchestration

*For any* content analysis, the system should invoke the appropriate AWS AI services: Rekognition for visual analysis, Transcribe for video audio (if applicable), and Bedrock for contextual interpretation.

**Validates: Requirements 8.1, 8.2, 8.3**

### Property 21: Confidence Threshold Filtering

*For any* AI service results with confidence scores, only violations with confidence ≥ 70% should be flagged as 'warning' or 'critical' severity.

**Validates: Requirements 8.4**

### Property 22: AI Service Retry Logic

*For any* AI service call that fails, the system should retry up to 3 times with exponential backoff before returning an error.

**Validates: Requirements 8.5**

### Property 23: Queue Management with Wait Time

*For any* analysis request when the processing queue exceeds capacity, the request should be queued and the response should include an estimated wait time.

**Validates: Requirements 9.2**

### Property 24: Partial Failure Handling

*For any* analysis where some components fail but others succeed, the system should return partial results with clear indication of which components failed.

**Validates: Requirements 10.2**

### Property 25: Service Unavailability Queuing

*For any* analysis request when an AI service is temporarily unavailable, the system should queue the request and notify the user of delayed processing rather than failing immediately.

**Validates: Requirements 10.3**

### Property 26: Error Logging with Reference IDs

*For any* unexpected error, the system should log detailed error information and return a user-friendly message that includes a unique support reference ID.

**Validates: Requirements 10.4**

### Property 27: Retry Without Re-upload

*For any* failed analysis operation, the system should provide a retry mechanism that uses the already-uploaded content without requiring the user to upload the file again.

**Validates: Requirements 10.5**

## Error Handling

### Upload Errors

**File Validation Errors**:
- Invalid format: Return 400 with message "Unsupported file format. Supported formats: MP4, MOV, AVI, WebM (video); JPEG, PNG, GIF, WebP (image)"
- File too large: Return 413 with message "File size exceeds 500MB limit"
- Missing file: Return 400 with message "No file provided"

**Upload Errors**:
- S3 upload failure: Return 500 with message "Upload failed due to server error. Please try again." + reference ID
- Network timeout: Return 504 with message "Upload timed out. Please check your connection and try again."
- Presigned URL expired: Return 410 with message "Upload link expired. Please request a new upload."

### Analysis Errors

**AI Service Errors**:
- Rekognition failure: Log error, retry up to 3 times, mark component as failed in partial results
- Transcribe failure: Log error, retry up to 3 times, continue with visual-only analysis
- Bedrock failure: Log error, retry up to 3 times, fall back to rule-based violation detection

**Partial Failure Strategy**:
- If visual analysis succeeds but audio fails: Return results with note "Audio analysis unavailable"
- If Bedrock fails: Use rule-based matching on Rekognition labels
- Always return whatever results are available rather than failing completely

**Timeout Handling**:
- Rekognition async jobs: Poll for max 5 minutes, then mark as timeout
- Transcribe jobs: Poll for max 10 minutes, then mark as timeout
- Bedrock inference: 30-second timeout per request

### Data Errors

**Corrupted File Handling**:
- If Rekognition cannot process file: Return error "File appears to be corrupted or in an unsupported format"
- If Transcribe cannot extract audio: Continue with visual-only analysis

**Missing Data Handling**:
- If DynamoDB record not found: Return 404 with message "Upload not found or expired"
- If S3 object deleted prematurely: Return 410 with message "Content no longer available"

### Rate Limiting

**API Gateway Limits**:
- 100 requests per second per IP
- Burst: 200 requests
- Exceeded: Return 429 with "Rate limit exceeded. Please try again in {seconds} seconds"

**SQS Queue Limits**:
- Max queue depth: 10,000 messages
- Exceeded: Return 503 with "Service temporarily at capacity. Estimated wait time: {minutes} minutes"

## Testing Strategy

### Dual Testing Approach

The testing strategy employs both unit tests and property-based tests to ensure comprehensive coverage:

- **Unit tests**: Verify specific examples, edge cases, and error conditions
- **Property tests**: Verify universal properties across all inputs using randomized test data

Both approaches are complementary and necessary. Unit tests catch concrete bugs in specific scenarios, while property tests verify general correctness across a wide range of inputs.

### Property-Based Testing Configuration

**Framework**: Use `fast-check` for TypeScript/JavaScript components, `hypothesis` for Python components

**Configuration**:
- Minimum 100 iterations per property test (due to randomization)
- Each property test must include a comment tag referencing the design document property
- Tag format: `// Feature: content-moderation-scanner, Property {number}: {property_text}`

**Example Property Test Structure** (TypeScript with fast-check):
```typescript
// Feature: content-moderation-scanner, Property 3: Unique Upload Identifiers
test('all upload IDs should be unique', () => {
  fc.assert(
    fc.property(
      fc.array(fc.record({
        fileName: fc.string(),
        fileSize: fc.integer(1, 500_000_000),
        fileType: fc.constantFrom('video/mp4', 'image/jpeg')
      }), { minLength: 2, maxLength: 100 }),
      async (uploadRequests) => {
        const uploadIds = await Promise.all(
          uploadRequests.map(req => uploadHandler.initiateUpload(req))
        );
        const uniqueIds = new Set(uploadIds.map(r => r.uploadId));
        expect(uniqueIds.size).toBe(uploadIds.length);
      }
    ),
    { numRuns: 100 }
  );
});
```

**Example Property Test Structure** (Python with hypothesis):
```python
# Feature: content-moderation-scanner, Property 9: Violation Severity Validity
@given(st.lists(st.builds(generate_violation)))
def test_violation_severity_validity(violations):
    """All violations should have valid severity levels"""
    valid_severities = {'critical', 'warning', 'info'}
    for violation in violations:
        assert violation['severity'] in valid_severities
```

### Unit Testing Strategy

**Focus Areas**:
1. **Specific Examples**: Test known good/bad inputs with expected outputs
2. **Edge Cases**: Boundary conditions (exactly 500MB, empty files, special characters)
3. **Error Conditions**: Specific failure scenarios (network errors, service timeouts)
4. **Integration Points**: Component interactions (Lambda → S3, Lambda → DynamoDB)

**Example Unit Tests**:
- Upload handler accepts valid MP4 file
- Upload handler rejects 501MB file
- Analysis lambda correctly parses Rekognition response
- Cleanup lambda deletes expired records
- Results API returns 404 for non-existent upload ID

### Integration Testing

**Test Scenarios**:
1. End-to-end upload → analysis → results retrieval flow
2. Multi-platform analysis with platform selection
3. Partial failure scenarios (one AI service fails)
4. Retry logic for failed operations
5. Cleanup after 24 hours

**Test Environment**:
- Use LocalStack for local AWS service emulation
- Mock Bedrock responses for consistent testing
- Use test fixtures for sample images and videos

### Performance Testing

**Load Tests**:
- 100 concurrent uploads
- 1000 uploads over 10 minutes
- Queue depth under high load

**Latency Tests**:
- Image analysis completion time (target: <60s for 95th percentile)
- Video analysis completion time (target: <5min for 95th percentile for 10min videos)
- API response times (target: <200ms for 95th percentile)

**Tools**: Artillery or k6 for load testing, CloudWatch for monitoring

### Security Testing

**Tests**:
1. Verify S3 encryption is enabled on all uploaded objects
2. Verify presigned URLs expire after specified time
3. Verify CORS configuration only allows authorized domains
4. Verify API authentication/authorization (if implemented)
5. Verify no sensitive data in logs or error messages

### Monitoring and Observability

**CloudWatch Metrics**:
- Upload success/failure rates
- Analysis completion times
- AI service error rates
- Queue depth and processing lag
- API latency (p50, p95, p99)

**CloudWatch Alarms**:
- Error rate > 5%
- Queue depth > 5000
- Analysis time > 10 minutes
- Lambda errors or throttling

**Logging**:
- Structured JSON logs with correlation IDs
- Log levels: ERROR (failures), WARN (retries), INFO (key events), DEBUG (detailed flow)
- Sensitive data redaction (no file content in logs)

**X-Ray Tracing**:
- Enable X-Ray for all Lambda functions
- Trace end-to-end request flow
- Identify bottlenecks and slow components

## Deployment Considerations

### Infrastructure as Code

**Tool**: AWS CDK (TypeScript) or Terraform

**Resources to Define**:
- S3 bucket with encryption, lifecycle, and CORS
- DynamoDB table with TTL and GSI
- Lambda functions with appropriate IAM roles
- SQS queue with DLQ
- API Gateway with usage plans
- CloudFront distribution for frontend
- EventBridge rules for cleanup
- CloudWatch alarms and dashboards

### CI/CD Pipeline

**Stages**:
1. **Build**: Compile TypeScript, bundle frontend, package Lambda functions
2. **Test**: Run unit tests and property tests
3. **Deploy to Staging**: Deploy to staging environment
4. **Integration Tests**: Run integration tests against staging
5. **Deploy to Production**: Deploy to production with gradual rollout
6. **Smoke Tests**: Verify production deployment

**Tools**: GitHub Actions, AWS CodePipeline, or GitLab CI

### Environment Configuration

**Environment Variables**:
- `S3_BUCKET_NAME`: Upload bucket name
- `DYNAMODB_TABLE_NAME`: Upload records table
- `SQS_QUEUE_URL`: Analysis queue URL
- `BEDROCK_MODEL_ID`: LLM model identifier
- `CONFIDENCE_THRESHOLD`: Minimum confidence for violations (default: 70)
- `RETENTION_HOURS`: Content retention period (default: 24)
- `MAX_FILE_SIZE_MB`: Maximum upload size (default: 500)

**Secrets** (stored in AWS Secrets Manager):
- API keys for external services (if any)
- Encryption keys for additional security layers

### Cost Optimization

**Strategies**:
1. Use S3 Intelligent-Tiering for uploaded files
2. Set appropriate Lambda memory/timeout to avoid over-provisioning
3. Use SQS batching to reduce Lambda invocations
4. Implement caching for policy configurations
5. Use CloudFront caching for frontend assets
6. Monitor and optimize AI service usage (most expensive component)

**Cost Monitoring**:
- Set up AWS Cost Explorer alerts
- Tag all resources for cost allocation
- Monitor per-upload cost metrics

### Scaling Considerations

**Auto-Scaling**:
- Lambda: Automatic scaling up to account limits
- DynamoDB: On-demand capacity mode for variable load
- SQS: No scaling needed (fully managed)

**Bottlenecks**:
- AI service rate limits (Rekognition, Transcribe, Bedrock)
- Lambda concurrent execution limits
- API Gateway throttling limits

**Mitigation**:
- Request limit increases from AWS for AI services
- Implement exponential backoff and jitter for retries
- Use reserved concurrency for critical Lambda functions
- Implement request queuing with wait time estimates

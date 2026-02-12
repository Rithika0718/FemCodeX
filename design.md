# Design Document: Agentic Honeypot

## Overview

The Agentic Honeypot is a distributed, AI-powered cybersecurity system that autonomously detects, analyzes, and responds to cyber threats. The architecture follows a microservices pattern with clear separation between threat capture, analysis, storage, and presentation layers.

The system consists of several key components:
- **Service Simulators**: Lightweight decoy services that mimic vulnerable systems
- **Attack Capture Engine**: High-performance logging and data collection layer
- **ML Analysis Pipeline**: Machine learning models for classification and anomaly detection
- **Alert Management System**: Real-time notification and response coordination
- **Data Storage Layer**: Time-series and relational databases for attack data
- **Monitoring Dashboard**: Web-based interface for visualization and analysis

The design prioritizes scalability, security isolation, and real-time processing while maintaining comprehensive attack data for historical analysis.

## Architecture

### System Architecture Diagram

```mermaid
graph TB
    subgraph "Attack Surface"
        SSH[SSH Simulator]
        HTTP[HTTP Simulator]
        FTP[FTP Simulator]
    end
    
    subgraph "Capture Layer"
        ACE[Attack Capture Engine]
        Queue[Message Queue]
    end
    
    subgraph "Analysis Layer"
        Classifier[Attack Classifier ML]
        Anomaly[Anomaly Detector ML]
        Processor[Attack Processor]
    end
    
    subgraph "Response Layer"
        AlertGen[Alert Generator]
        AutoResp[Auto Response Engine]
    end
    
    subgraph "Storage Layer"
        TSDB[(Time Series DB)]
        RelDB[(Relational DB)]
        Archive[(Cold Storage)]
    end
    
    subgraph "Presentation Layer"
        API[REST API]
        Dashboard[Web Dashboard]
    end
    
    SSH --> ACE
    HTTP --> ACE
    FTP --> ACE
    ACE --> Queue
    Queue --> Processor
    Processor --> Classifier
    Processor --> Anomaly
    Classifier --> AlertGen
    Anomaly --> AlertGen
    AlertGen --> AutoResp
    Processor --> TSDB
    Processor --> RelDB
    RelDB --> Archive
    API --> RelDB
    API --> TSDB
    Dashboard --> API
```

### Component Interaction Flow

1. **Attack Detection**: Simulated services receive connections and forward raw data to the Attack Capture Engine
2. **Data Capture**: The capture engine validates, enriches, and queues attack data
3. **Processing**: The attack processor consumes queued messages and coordinates analysis
4. **ML Analysis**: Classification and anomaly detection models analyze attack patterns
5. **Alerting**: High-priority threats trigger real-time alerts through configured channels
6. **Response**: Automated response actions are executed based on attack classification
7. **Storage**: All attack data is persisted to time-series and relational databases
8. **Presentation**: The dashboard queries the API to display real-time and historical data

## Components and Interfaces

### 1. Service Simulators

**Responsibility**: Mimic vulnerable services to attract and interact with attackers

**Interface**:
```
ServiceSimulator:
  - start(port: int, config: ServiceConfig) -> Result
  - stop() -> Result
  - handle_connection(connection: Connection) -> AttackEvent
  - get_status() -> ServiceStatus
```

**Implementation Notes**:
- Each simulator runs in its own isolated process
- Implements protocol-specific handshakes (SSH banner, HTTP headers, FTP welcome)
- Captures all input/output for analysis
- Implements timeouts to prevent resource exhaustion
- Supports configurable response behaviors

**Supported Services**:
- SSH: Simulates OpenSSH with fake authentication
- HTTP: Simulates web server with common vulnerable endpoints
- FTP: Simulates FTP server with directory listing

### 2. Attack Capture Engine

**Responsibility**: Collect, validate, and enrich attack data from simulators

**Interface**:
```
AttackCaptureEngine:
  - capture(event: AttackEvent) -> Result
  - enrich(event: AttackEvent) -> EnrichedAttackEvent
  - validate(event: AttackEvent) -> ValidationResult
  - queue(event: EnrichedAttackEvent) -> Result
```

**Data Enrichment**:
- GeoIP lookup for attacker location
- Reverse DNS lookup for hostname
- Timestamp normalization to UTC
- Attack fingerprinting (hash of payload)

**Validation Rules**:
- IP address format validation
- Timestamp within acceptable range
- Payload size limits (max 10MB)
- Required fields present

### 3. Attack Processor

**Responsibility**: Coordinate attack analysis and storage

**Interface**:
```
AttackProcessor:
  - process(event: EnrichedAttackEvent) -> ProcessedAttack
  - classify(event: EnrichedAttackEvent) -> Classification
  - detect_anomaly(event: EnrichedAttackEvent) -> AnomalyScore
  - store(attack: ProcessedAttack) -> Result
```

**Processing Pipeline**:
1. Dequeue attack event from message queue
2. Send to classifier for attack type identification
3. Send to anomaly detector for scoring
4. Combine results into ProcessedAttack
5. Persist to storage
6. Trigger alerts if necessary

### 4. Attack Classifier (ML Component)

**Responsibility**: Categorize attacks into predefined types using machine learning

**Interface**:
```
AttackClassifier:
  - classify(features: AttackFeatures) -> Classification
  - get_confidence() -> float
  - retrain(training_data: List[LabeledAttack]) -> Result
  - get_model_metrics() -> ModelMetrics
```

**Attack Types**:
- Brute Force (SSH/FTP password guessing)
- SQL Injection
- Command Injection
- Directory Traversal
- Port Scanning
- Malware Upload
- DDoS Attempt
- Unclassified

**Model Architecture**:
- Algorithm: Random Forest or Gradient Boosting
- Features: payload length, character distribution, protocol patterns, timing patterns
- Training: Supervised learning on labeled attack dataset
- Accuracy target: 85% minimum

**Feature Extraction**:
- Payload entropy
- Character n-grams (2-4 grams)
- Protocol-specific patterns (SQL keywords, shell commands)
- Request frequency and timing
- Payload size distribution

### 5. Anomaly Detector (ML Component)

**Responsibility**: Identify unusual or novel attack patterns

**Interface**:
```
AnomalyDetector:
  - detect(features: AttackFeatures) -> AnomalyScore
  - update_baseline(attack: ProcessedAttack) -> Result
  - get_threshold() -> float
  - set_threshold(threshold: float) -> Result
```

**Model Architecture**:
- Algorithm: Isolation Forest or Autoencoder
- Unsupervised learning approach
- Anomaly score: 0.0 (normal) to 1.0 (highly anomalous)
- High-priority threshold: 0.7

**Baseline Adaptation**:
- Rolling window of last 10,000 attacks
- Periodic retraining (daily)
- Outlier detection on feature space

### 6. Alert Generator

**Responsibility**: Create and dispatch real-time alerts for critical threats

**Interface**:
```
AlertGenerator:
  - generate_alert(attack: ProcessedAttack) -> Alert
  - send_alert(alert: Alert, channels: List[Channel]) -> Result
  - configure_channels(config: AlertConfig) -> Result
  - get_alert_history() -> List[Alert]
```

**Alert Channels**:
- Email (SMTP)
- Webhook (HTTP POST)
- SMS (via Twilio or similar)
- Syslog

**Alert Priority Levels**:
- Critical: Anomaly score > 0.9 or known malware
- High: Anomaly score > 0.7 or brute force
- Medium: Classified attacks with confidence > 0.8
- Low: All other attacks

**Retry Logic**:
- Max retries: 3
- Backoff: Exponential (1s, 2s, 4s)
- Failure logging for manual review

### 7. Auto Response Engine

**Responsibility**: Execute automated responses to detected threats

**Interface**:
```
AutoResponseEngine:
  - execute_response(attack: ProcessedAttack, action: ResponseAction) -> Result
  - configure_rules(rules: List[ResponseRule]) -> Result
  - get_blocked_ips() -> List[IPAddress]
  - unblock_ip(ip: IPAddress) -> Result
```

**Response Actions**:
- IP blocking (temporary or permanent)
- Payload extraction and storage
- Honeypot behavior modification
- External system notification

**Response Rules**:
```
ResponseRule:
  - condition: AttackCondition (type, severity, frequency)
  - action: ResponseAction
  - duration: Optional[Duration]
  - enabled: bool
```

### 8. Data Storage Layer

**Responsibility**: Persist attack data for real-time and historical analysis

**Time-Series Database (InfluxDB or TimescaleDB)**:
- Real-time attack metrics
- Attack counts by type, IP, time window
- Anomaly scores over time
- System performance metrics

**Relational Database (PostgreSQL)**:
- Complete attack records
- Alert history
- Configuration data
- User accounts and permissions

**Schema**:
```
attacks:
  - id: UUID (primary key)
  - timestamp: DateTime (indexed)
  - source_ip: IPAddress (indexed)
  - attack_type: String (indexed)
  - payload: Text
  - payload_hash: String
  - classification_confidence: Float
  - anomaly_score: Float
  - geo_location: JSON
  - service_type: String
  - response_actions: JSON

alerts:
  - id: UUID (primary key)
  - attack_id: UUID (foreign key)
  - priority: String
  - created_at: DateTime
  - sent_at: DateTime
  - channels: JSON
  - status: String
```

**Archival Strategy**:
- Data older than 90 days moved to cold storage (S3 or similar)
- Compressed and encrypted archives
- Metadata retained in relational DB for querying

### 9. REST API

**Responsibility**: Provide programmatic access to honeypot data and controls

**Endpoints**:
```
GET /api/v1/attacks
  - Query parameters: start_time, end_time, attack_type, source_ip, limit
  - Returns: Paginated list of attacks

GET /api/v1/attacks/{id}
  - Returns: Detailed attack information

GET /api/v1/statistics
  - Query parameters: time_range, group_by
  - Returns: Aggregated attack statistics

GET /api/v1/alerts
  - Query parameters: start_time, end_time, priority
  - Returns: List of alerts

POST /api/v1/response/block
  - Body: {ip: string, duration: int}
  - Returns: Success/failure

GET /api/v1/export
  - Query parameters: format (json/csv), filters
  - Returns: Exported attack data
```

**Authentication**: JWT-based authentication with role-based access control

### 10. Web Dashboard

**Responsibility**: Provide visual interface for monitoring and analysis

**Features**:
- Real-time attack feed (WebSocket connection)
- Attack statistics dashboard (charts and graphs)
- Geographic attack map
- Attack type distribution pie chart
- Timeline view of attacks
- Search and filter interface
- Individual attack detail view
- Alert management interface
- System health monitoring

**Technology Stack**:
- Frontend: React or Vue.js
- Charting: D3.js or Chart.js
- Real-time updates: WebSocket
- State management: Redux or Vuex

## Data Models

### AttackEvent
```
AttackEvent:
  - timestamp: DateTime
  - source_ip: IPAddress
  - source_port: int
  - destination_port: int
  - service_type: ServiceType (SSH, HTTP, FTP)
  - raw_payload: bytes
  - connection_duration: Duration
```

### EnrichedAttackEvent
```
EnrichedAttackEvent (extends AttackEvent):
  - geo_location: GeoLocation
  - reverse_dns: Optional[String]
  - payload_hash: String
  - normalized_timestamp: DateTime (UTC)
```

### Classification
```
Classification:
  - attack_type: AttackType
  - confidence: float (0.0 to 1.0)
  - features_used: List[String]
  - model_version: String
```

### AnomalyScore
```
AnomalyScore:
  - score: float (0.0 to 1.0)
  - is_anomalous: bool (score > threshold)
  - contributing_features: List[String]
  - baseline_deviation: float
```

### ProcessedAttack
```
ProcessedAttack:
  - id: UUID
  - event: EnrichedAttackEvent
  - classification: Classification
  - anomaly: AnomalyScore
  - priority: Priority (LOW, MEDIUM, HIGH, CRITICAL)
  - processed_at: DateTime
```

### Alert
```
Alert:
  - id: UUID
  - attack: ProcessedAttack
  - priority: Priority
  - message: String
  - channels: List[Channel]
  - created_at: DateTime
  - sent_at: Optional[DateTime]
  - status: AlertStatus (PENDING, SENT, FAILED)
```

### ResponseAction
```
ResponseAction:
  - type: ActionType (BLOCK_IP, EXTRACT_PAYLOAD, NOTIFY)
  - parameters: Dict[String, Any]
  - executed_at: DateTime
  - result: ActionResult
```

## Correctness Properties


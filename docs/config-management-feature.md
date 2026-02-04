# Software Requirements Specification
## Dynamic Configuration Management System for Spring Cloud Gateway

### Project Information
- **Project Name**: Dynamic Configuration Management System for Spring Cloud Gateway
- **Version**: 1.0
- **Created Date**: September 4, 2025
- **Requestor**: Junior Java Developer
- **Analyst**: Requirements Specification and Elicitation Expert

---

## 1. Project Overview

### 1.1 Objectives
Build a dynamic configuration management system for Spring Cloud Gateway (SCG) in the lending system, allowing:
- Management of routing configuration via web interface instead of properties files
- Synchronization of configuration from database to SCG instances with near real-time latency (maximum 1 minute)
- Minimizing application redeployment when configuration changes
- Support for multi-environment with scalability

### 1.2 Scope
- **In Scope**: Management of SCG routes configuration, system metadata, loan routing mappings
- **Out of Scope**: Load balancing, service discovery, monitoring services

### 1.3 System Architecture
- **Frontend**: Integration into existing Angular web application
- **Backend**: API endpoints exposed from SCG itself
- **Database**: Oracle Database (production)
- **Environments**: PILOT, PROD, MULTI_DC (expandable)

---

## 2. Database Schema Design (Oracle)

### 2.1 Environment Table
```sql
CREATE TABLE SCG_ENVIRONMENTS (
    ENV_ID VARCHAR2(50) PRIMARY KEY,
    ENV_NAME VARCHAR2(100) NOT NULL,
    DESCRIPTION VARCHAR2(500),
    IS_ACTIVE NUMBER(1) DEFAULT 1,
    CREATED_DATE DATE DEFAULT SYSDATE,
    MODIFIED_DATE DATE DEFAULT SYSDATE
);
```

### 2.2 Configuration Version Table
```sql
CREATE TABLE SCG_CONFIG_VERSIONS (
    VERSION_ID NUMBER PRIMARY KEY,
    ENV_ID VARCHAR2(50) NOT NULL,
    VERSION_NUMBER NUMBER NOT NULL,
    DESCRIPTION VARCHAR2(500),
    CREATED_BY VARCHAR2(100),
    CREATED_DATE DATE DEFAULT SYSDATE,
    IS_ACTIVE NUMBER(1) DEFAULT 1,
    CONSTRAINT FK_CONFIG_ENV FOREIGN KEY (ENV_ID) REFERENCES SCG_ENVIRONMENTS(ENV_ID)
);

CREATE SEQUENCE SCG_CONFIG_VERSION_SEQ START WITH 1 INCREMENT BY 1;
```

### 2.3 System Metadata Table 
```sql
CREATE TABLE SCG_SYSTEM_METADATA (
    METADATA_ID NUMBER PRIMARY KEY,
    VERSION_ID NUMBER NOT NULL,
    TYPE_SYSTEM VARCHAR2(100) NOT NULL,
    URL VARCHAR2(500) NOT NULL,
    DESCRIPTION VARCHAR2(500),
    CONTEXT_PATH VARCHAR2(200),
    IS_ENABLED NUMBER(1) DEFAULT 1,
    CONSTRAINT FK_METADATA_VERSION FOREIGN KEY (VERSION_ID) REFERENCES SCG_CONFIG_VERSIONS(VERSION_ID)
);

CREATE SEQUENCE SCG_SYSTEM_METADATA_SEQ START WITH 1 INCREMENT BY 1;
```

### 2.4 Supported Loan Types Table
```sql
CREATE TABLE SCG_SUPPORTED_LOAN_TYPES (
    LOAN_TYPE_ID NUMBER PRIMARY KEY,
    METADATA_ID NUMBER NOT NULL,
    LOAN_TYPE VARCHAR2(100) NOT NULL,
    CONSTRAINT FK_LOAN_TYPE_METADATA FOREIGN KEY (METADATA_ID) REFERENCES SCG_SYSTEM_METADATA(METADATA_ID)
);

CREATE SEQUENCE SCG_LOAN_TYPE_SEQ START WITH 1 INCREMENT BY 1;
```

### 2.5 Route Definitions Table
```sql
CREATE TABLE SCG_ROUTE_DEFINITIONS (
    ROUTE_ID NUMBER PRIMARY KEY,
    VERSION_ID NUMBER NOT NULL,
    SOURCE_PATH VARCHAR2(500) NOT NULL,
    HTTP_METHOD VARCHAR2(10) NOT NULL,
    DESCRIPTION VARCHAR2(500),
    IS_ENABLED NUMBER(1) DEFAULT 1,
    CONSTRAINT FK_ROUTE_VERSION FOREIGN KEY (VERSION_ID) REFERENCES SCG_CONFIG_VERSIONS(VERSION_ID)
);

CREATE SEQUENCE SCG_ROUTE_DEF_SEQ START WITH 1 INCREMENT BY 1;
```

### 2.6 Loan Type Destination Mappings Table
```sql
CREATE TABLE SCG_LOAN_TYPE_MAPPINGS (
    MAPPING_ID NUMBER PRIMARY KEY,
    ROUTE_ID NUMBER NOT NULL,
    DESTINATION_PATH VARCHAR2(500) NOT NULL,
    LOAN_TYPES CLOB NOT NULL, -- JSON array of loan types
    CONSTRAINT FK_MAPPING_ROUTE FOREIGN KEY (ROUTE_ID) REFERENCES SCG_ROUTE_DEFINITIONS(ROUTE_ID)
);

CREATE SEQUENCE SCG_LOAN_MAPPING_SEQ START WITH 1 INCREMENT BY 1;
```

### 2.7 Gateway Routes Table (SCG Routes)
```sql
CREATE TABLE SCG_GATEWAY_ROUTES (
    GATEWAY_ROUTE_ID NUMBER PRIMARY KEY,
    VERSION_ID NUMBER NOT NULL,
    ROUTE_ID_NAME VARCHAR2(200) NOT NULL,
    TARGET_SYSTEM VARCHAR2(100) NOT NULL,
    URI_TEMPLATE VARCHAR2(500) NOT NULL,
    PATH_PATTERN VARCHAR2(500) NOT NULL,
    ROUTE_ORDER NUMBER DEFAULT 0,
    IS_ENABLED NUMBER(1) DEFAULT 1,
    CONSTRAINT FK_GATEWAY_VERSION FOREIGN KEY (VERSION_ID) REFERENCES SCG_CONFIG_VERSIONS(VERSION_ID)
);

CREATE SEQUENCE SCG_GATEWAY_ROUTE_SEQ START WITH 1 INCREMENT BY 1;
```

### 2.8 Indexes for Performance Optimization
```sql
CREATE INDEX IDX_CONFIG_ENV_ACTIVE ON SCG_CONFIG_VERSIONS(ENV_ID, IS_ACTIVE);
CREATE INDEX IDX_SYSTEM_META_VERSION ON SCG_SYSTEM_METADATA(VERSION_ID);
CREATE INDEX IDX_ROUTE_DEF_VERSION ON SCG_ROUTE_DEFINITIONS(VERSION_ID);
CREATE INDEX IDX_GATEWAY_ROUTE_VERSION ON SCG_GATEWAY_ROUTES(VERSION_ID);
```

---

## 3. Functional Requirements

### 3.1 Environment Management
**FR-ENV-001**: System must allow viewing list of all environments
- **Input**: Request from authenticated user
- **Output**: List of environments with ENV_ID, ENV_NAME, DESCRIPTION, IS_ACTIVE information
- **Business Rules**: Only display environments with IS_ACTIVE = 1

**FR-ENV-002**: System must allow adding new environment
- **Input**: ENV_ID, ENV_NAME, DESCRIPTION
- **Output**: Success/failure notification
- **Business Rules**: ENV_ID must be unique, no special characters

### 3.2 Configuration Version Management
**FR-VER-001**: System must automatically create new version when configuration changes
- **Input**: Environment ID, change description, executing user
- **Output**: New version ID created
- **Business Rules**: Version number auto-increments within same environment

**FR-VER-002**: System must allow rollback to previous version
- **Input**: Environment ID, Target version ID
- **Output**: Success notification and new active version
- **Business Rules**: Only allow rollback to valid versions with complete data

### 3.3 System Metadata Management
**FR-SYS-001**: System must allow CRUD operations on system metadata
- **Input**: Type system, URL, description, context path, supported loan types
- **Output**: Success/failure notification and saved data
- **Business Rules**:
    - URL must have valid format (http/https)
    - Type system must be unique within same version
    - Context path can be empty

**FR-SYS-002**: System must validate connectivity to target service
- **Input**: Target service URL
- **Output**: Connection test result (success/failed + response time)
- **Business Rules**: Timeout after 10 seconds, retry 3 times if failed

### 3.4 Route Definitions Management
**FR-ROUTE-001**: System must allow CRUD operations on route definitions
- **Input**: Source path, HTTP method, loan type mappings
- **Output**: Successfully saved route with validation
- **Business Rules**:
    - Source path must start with "/"
    - HTTP method must be from list: GET, POST, PUT, DELETE, PATCH
    - No duplicate source path + HTTP method within same version

**FR-ROUTE-002**: System must validate loan type mappings
- **Input**: Destination path, list of loan types
- **Output**: Validation result and suggestions
- **Business Rules**:
    - Destination path must start with "/"
    - Loan types must exist in system metadata
    - No duplicate loan types within same route

### 3.5 Configuration Synchronization
**FR-SYNC-001**: SCG must poll to check configuration version periodically
- **Input**: Current environment ID
- **Output**: Latest version of that environment
- **Business Rules**:
    - Polling interval: 30 seconds
    - Only load new configuration when version differs
    - Log every version check

**FR-SYNC-002**: SCG must load new configuration when version change detected
- **Input**: New version ID
- **Output**: Configuration applied to SCG runtime
- **Business Rules**:
    - Backup old configuration before applying new
    - Validate configuration before applying
    - Rollback if error during apply

### 3.6 Import/Export Configuration
**FR-IMPORT-001**: System must allow exporting configuration to JSON file
- **Input**: Environment ID, Version ID (optional)
- **Output**: JSON file containing entire configuration
- **Business Rules**: Include metadata about environment and version info

**FR-IMPORT-002**: System must allow importing configuration from JSON file
- **Input**: JSON file and target environment
- **Output**: Preview changes and confirmation to apply
- **Business Rules**:
    - Validate JSON format before import
    - Show diff with current configuration
    - Create backup before applying import

### 3.7 Configuration History & Audit
**FR-HISTORY-001**: System must save history of all configuration changes
- **Input**: All CRUD operations on configuration
- **Output**: Audit log with user, timestamp, action, old/new values
- **Business Rules**: Cannot delete audit logs, 2-year retention

**FR-HISTORY-002**: System must allow comparison between 2 versions
- **Input**: 2 Version IDs to compare
- **Output**: Detailed diff showing added/modified/deleted items
- **Business Rules**: Highlight changes and allow detailed drill-down

---

## 4. Non-Functional Requirements

### 4.1 Performance Requirements
**NFR-PERF-001**: API response time must be ≤ 2 seconds for 95% of requests
**NFR-PERF-002**: Configuration polling overhead must be ≤ 100ms
**NFR-PERF-003**: System must support 50 concurrent users accessing admin portal

### 4.2 Availability Requirements
**NFR-AVAIL-001**: Uptime ≥ 99.9% (maximum downtime 8.76 hours/year)
**NFR-AVAIL-002**: Configuration sync failure must not disrupt SCG operation
**NFR-AVAIL-003**: Database connectivity loss must fallback to cached configuration

### 4.3 Security Requirements
**NFR-SEC-001**: All API calls must be authenticated and authorized
**NFR-SEC-002**: Sensitive data (URLs, paths) must be encrypted in database
**NFR-SEC-003**: Audit log must include IP address and user session info

### 4.4 Scalability Requirements
**NFR-SCALE-001**: System must support adding new environments without code changes
**NFR-SCALE-002**: Database schema must support ≥ 100 routes per environment
**NFR-SCALE-003**: Polling mechanism must scale with increasing number of SCG instances

### 4.5 Reliability Requirements
**NFR-REL-001**: 100% data consistency between database and SCG runtime config
**NFR-REL-002**: Configuration rollback must succeed 100% if target version valid
**NFR-REL-003**: Import/export operations must have transaction rollback capability

### 4.6 Usability Requirements
**NFR-USAB-001**: Interface must be responsive on desktop and tablet
**NFR-USAB-002**: Error messages must be specific and actionable
**NFR-USAB-003**: Configuration changes must have confirmation dialogs

---

## 5. API Specifications

### 5.1 Environment Management APIs

```http
GET /api/v1/environments
Response: [
  {
    "envId": "PILOT",
    "envName": "Pilot Environment", 
    "description": "Internal testing environment",
    "isActive": true,
    "createdDate": "2025-09-04T10:00:00Z"
  }
]
```

```http
POST /api/v1/environments
Request: {
  "envId": "NEW_ENV",
  "envName": "New Environment",
  "description": "New environment for testing"
}
Response: {
  "success": true,
  "message": "Environment created successfully"
}
```

### 5.2 Configuration Version APIs

```http
GET /api/v1/environments/{envId}/versions
Response: [
  {
    "versionId": 1,
    "versionNumber": 1,
    "description": "Initial configuration",
    "createdBy": "admin",
    "createdDate": "2025-09-04T10:00:00Z",
    "isActive": true
  }
]
```

```http
POST /api/v1/environments/{envId}/versions/{versionId}/rollback
Response: {
  "success": true,
  "newVersionId": 5,
  "message": "Rolled back to version 3 successfully"
}
```

### 5.3 System Metadata APIs

```http
GET /api/v1/environments/{envId}/system-metadata
Response: [
  {
    "metadataId": 1,
    "typeSystem": "mb-loanld",
    "url": "http://10.1.27.43:8888",
    "description": "Loan service mb-loanld",
    "contextPath": "/mb-loanld",
    "supportedLoanTypes": ["LD_KHCN_QN", "LD_SAVING"],
    "isEnabled": true
  }
]
```

```http
POST /api/v1/environments/{envId}/system-metadata
Request: {
  "typeSystem": "new-service",
  "url": "http://10.1.27.44:9999", 
  "description": "New loan service",
  "contextPath": "/new-service",
  "supportedLoanTypes": ["NEW_LOAN_TYPE"]
}
```

```http
POST /api/v1/system-metadata/test-connectivity
Request: {
  "url": "http://10.1.27.43:8888"
}
Response: {
  "success": true,
  "responseTime": 245,
  "statusCode": 200,
  "message": "Connection successful"
}
```

### 5.4 Route Definition APIs

```http
GET /api/v1/environments/{envId}/routes
Response: [
  {
    "routeId": 1,
    "sourcePath": "/mb-loan-gateway/v1.0/request-create",
    "httpMethod": "POST",
    "loanTypeMappings": [
      {
        "destinationPath": "/loanld/v3.1/request-create",
        "loanTypes": ["LD_KHCN_QN"]
      }
    ],
    "isEnabled": true
  }
]
```

### 5.5 Configuration Sync APIs

```http
GET /api/v1/environments/{envId}/current-version
Response: {
  "versionId": 3,
  "versionNumber": 3,
  "lastModified": "2025-09-04T15:30:00Z"
}
```

```http
GET /api/v1/environments/{envId}/versions/{versionId}/full-config
Response: {
  "version": {...},
  "systemMetadata": [...],
  "routes": [...],
  "gatewayRoutes": [...]
}
```

### 5.6 Import/Export APIs

```http
GET /api/v1/environments/{envId}/export?versionId={versionId}
Response: JSON file download

POST /api/v1/environments/{envId}/import/preview
Request: FormData with JSON file
Response: {
  "changes": {
    "added": [...],
    "modified": [...], 
    "deleted": [...]
  },
  "warnings": [...],
  "errors": [...]
}

POST /api/v1/environments/{envId}/import/apply
Request: FormData with JSON file + confirmationToken
Response: {
  "success": true,
  "newVersionId": 8,
  "message": "Configuration imported successfully"
}
```

---

## 6. Use Cases

### 6.1 Use Case: Add New Route Definition
**Actor**: Configuration Administrator
**Preconditions**: User is logged in and has edit configuration permission
**Main Flow**:
1. User selects environment to configure
2. User clicks "Add New Route"
3. System displays route creation form
4. User enters source path, HTTP method
5. User adds loan type mappings with destination paths
6. User clicks "Validate"
7. System validates and displays results
8. User clicks "Save"
9. System creates new version and saves configuration
10. System displays success notification

**Alternative Flows**:
- 7a. Validation failed: System displays specific errors, user corrects and validates again
- 9a. Save failed: System displays error and rollback changes

### 6.2 Use Case: Rollback Configuration
**Actor**: Configuration Administrator  
**Preconditions**: Environment has at least 2 versions
**Main Flow**:
1. User selects environment
2. User clicks "Version History"
3. System displays list of versions
4. User selects version to rollback and clicks "Rollback"
5. System displays confirmation dialog with preview changes
6. User confirms rollback
7. System creates new version with configuration from selected version
8. System marks new version as active
9. SCG instances will automatically sync new version within 1 minute

### 6.3 Use Case: Import Configuration
**Actor**: Configuration Administrator
**Preconditions**: User has valid exported JSON file
**Main Flow**:
1. User selects environment
2. User clicks "Import Configuration"
3. User uploads JSON file
4. System validates file format
5. System displays preview changes
6. User reviews changes and clicks "Apply Import"
7. System creates backup of current configuration
8. System applies changes and creates new version
9. System displays import success notification

---

## 7. Technical Architecture

### 7.1 Component Diagram
```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Angular Web   │────│   SCG Gateway    │────│  Target Service │
│   Admin Panel   │    │   + API Layer    │    │   (Loan System) │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                                │
                                │
                    ┌──────────────────┐
                    │  Oracle Database │
                    │   (Production)   │
                    └──────────────────┘
```

### 7.2 Configuration Sync Flow
```
┌─────────────┐    ┌──────────────┐    ┌─────────────┐
│ SCG Instance│────│    Scheduler │────│  Database   │
│             │    │  (30s poll)  │    │             │
└─────────────┘    └──────────────┘    └─────────────┘
       │                   │                   │
       │                   │                   │
   Load Config ────── Check Version ───── Get Latest
                                          Version
```

### 7.3 Error Handling Strategy
- **Database Connection Loss**: Use cached configuration, log errors, alert ops team
- **Invalid Configuration**: Reject changes, maintain current config, provide detailed error messages
- **Partial Load Failure**: Atomic rollback, preserve system stability
- **Version Conflict**: Last-writer-wins with conflict detection and user notification

---

## 8. Implementation Phases

### Phase 1: Database and Basic APIs (2 weeks)
- Create database schema
- Implement basic CRUD APIs for environments and system metadata
- Basic authentication/authorization integration

### Phase 2: Configuration Management (3 weeks)
- Route definition management
- Configuration versioning
- Basic validation and error handling

### Phase 3: Sync Mechanism (2 weeks)
- Polling scheduler implementation
- Configuration loading into SCG runtime
- Error handling and fallback mechanisms

### Phase 4: Advanced Features (3 weeks)
- Import/export functionality
- Configuration diff and history
- Rollback capability

### Phase 5: UI Integration (2 weeks)
- Angular components integration
- User testing and bug fixes
- Documentation and deployment guide

---

## 9. Acceptance Criteria

### 9.1 Core Functionality
- ✅ Administrator can CRUD all configuration entities
- ✅ SCG instances sync configuration within 1 minute
- ✅ Rollback successfully to any valid version
- ✅ Import/export works without errors with files ≤ 10MB

### 9.2 Data Integrity
- ✅ No configuration loss when system errors occur
- ✅ Version history maintained accurately
- ✅ Complete audit trail for all changes

### 9.3 Performance
- ✅ API response time ≤ 2s for 95% of requests
- ✅ Configuration sync ≤ 100ms overhead
- ✅ Database queries optimized with proper indexes

### 9.4 User Experience
- ✅ Validation errors clear and actionable
- ✅ Configuration preview before applying
- ✅ Responsive UI on desktop and tablet

---

## 10. Risk Management

### 10.1 Technical Risks
- **Risk**: Database performance degradation with large datasets
    - **Mitigation**: Implement pagination, optimize queries, regular index maintenance

- **Risk**: SCG instances cannot sync new configuration
    - **Mitigation**: Health check endpoints, alerting, manual sync capability

### 10.2 Operational Risks
- **Risk**: Wrong configuration causing system downtime
    - **Mitigation**: Validation rules, preview changes, quick rollback capability

- **Risk**: Concurrent modifications conflict
    - **Mitigation**: Optimistic locking, conflict detection, user notifications

### 10.3 Security Risks
- **Risk**: Unauthorized access to configuration data
    - **Mitigation**: Role-based access control, audit logging, API authentication

---

**End of Software Requirements Document**

*This document has been built based on IREB and IEEE 830 standards, ensuring clarity, completeness, and verifiability.*
# LTI - Applicant Tracking System
## Design and Documentation

---

## 1. Brief Description of LTI Software

### Overview
LTI (Leading Talent Intelligence) is a next-generation Applicant Tracking System (ATS) designed to revolutionize how HR departments and recruitment teams manage the entire talent acquisition lifecycle. Built with modern technology and AI-first principles, LTI transforms traditional recruitment processes into efficient, collaborative, and intelligent workflows.

### Added Value
- **AI-Powered Candidate Matching**: Advanced machine learning algorithms analyze candidate profiles, job requirements, and historical hiring data to provide intelligent candidate-job matching with accuracy scores
- **Real-Time Collaboration**: Live collaboration tools enable recruiters, hiring managers, and team members to work together seamlessly with instant notifications, shared notes, and synchronized updates
- **Workflow Automation**: Configurable automation rules reduce manual tasks by up to 70%, handling everything from initial screening to interview scheduling and follow-ups
- **Predictive Analytics**: Data-driven insights help predict candidate success, optimize hiring timelines, and identify bottlenecks in the recruitment process
- **Seamless Integration**: Native integrations with job boards, LinkedIn, email systems, calendar applications, and HRIS platforms create a unified recruitment ecosystem

### Competitive Advantages
1. **AI-First Architecture**: Unlike legacy ATS systems that bolt on AI features, LTI is built from the ground up with AI as a core component, enabling more sophisticated automation and insights
2. **Modern User Experience**: Intuitive, mobile-first design that requires minimal training, reducing adoption barriers and increasing user satisfaction
3. **Real-Time Collaboration**: Unlike competitors that rely on email chains and separate tools, LTI provides built-in collaboration features that keep all stakeholders aligned
4. **Scalable Cloud Infrastructure**: Built on modern cloud architecture, LTI scales effortlessly from startups to enterprise-level organizations
5. **Open API Architecture**: Comprehensive RESTful APIs enable custom integrations and extensibility, allowing organizations to tailor LTI to their specific needs

---

## 2. Main Functions

### Core Functions

#### 2.1 Job Posting and Management
- Create and publish job postings to multiple channels simultaneously
- Manage job descriptions with rich text editing and templates
- Track posting performance and optimize job descriptions based on candidate response
- Manage job requisitions with approval workflows

#### 2.2 Candidate Sourcing and Application Management
- Receive and organize applications from multiple sources (career site, job boards, referrals)
- AI-powered resume parsing and data extraction
- Candidate profile creation with comprehensive information management
- Application status tracking through the entire recruitment funnel

#### 2.3 AI-Powered Candidate Matching
- Automatic candidate-job matching with compatibility scores
- Skill and experience analysis
- Cultural fit assessment based on company values
- Ranking and recommendation engine

#### 2.4 Interview Management
- Automated interview scheduling with calendar integration
- Video interview capabilities (integrated or third-party)
- Interview feedback collection and aggregation
- Interview scorecards and evaluation templates

#### 2.5 Collaboration and Communication
- Real-time messaging between team members
- Shared candidate notes and evaluations
- @mentions and notifications
- Activity feeds and audit trails

#### 2.6 Workflow Automation
- Automated email responses and follow-ups
- Smart routing of candidates based on rules
- Automated status updates and notifications
- Custom workflow builder for unique processes

#### 2.7 Analytics and Reporting
- Real-time dashboards with key recruitment metrics
- Time-to-hire and cost-per-hire analytics
- Source effectiveness tracking
- Custom report builder
- Predictive hiring analytics

#### 2.8 Integration Management
- Job board integrations (LinkedIn, Indeed, Glassdoor, etc.)
- Calendar integrations (Google Calendar, Outlook)
- Email integrations (Gmail, Outlook)
- HRIS integrations (Workday, BambooHR, etc.)
- Background check service integrations

---

## 3. Lean Canvas Diagram

```mermaid
graph TB
    subgraph Problem["PROBLEM"]
        P1["HR departments waste time on manual tasks"]
        P2["Poor collaboration between recruiters and managers"]
        P3["Difficulty finding the right candidates"]
        P4["Lack of visibility into recruitment metrics"]
    end
    
    subgraph Solution["SOLUTION"]
        S1["AI-powered automation"]
        S2["Real-time collaboration tools"]
        S3["Intelligent candidate matching"]
        S4["Comprehensive analytics dashboard"]
    end
    
    subgraph KeyMetrics["KEY METRICS"]
        M1["Time-to-hire reduction"]
        M2["Cost-per-hire"]
        M3["Candidate quality score"]
        M4["User adoption rate"]
    end
    
    subgraph UniqueValue["UNIQUE VALUE PROPOSITION"]
        UVP["The AI-first ATS that reduces hiring time by 50% while improving candidate quality"]
    end
    
    subgraph UnfairAdvantage["UNFAIR ADVANTAGE"]
        UA["Proprietary AI matching algorithm trained on millions of successful hires"]
    end
    
    subgraph Channels["CHANNELS"]
        C1["Direct sales to HR departments"]
        C2["Partnerships with HR consultancies"]
        C3["Online marketing and content"]
        C4["Product demos and free trials"]
    end
    
    subgraph CustomerSegments["CUSTOMER SEGMENTS"]
        CS1["Mid-size companies 100-1000 employees"]
        CS2["Fast-growing startups"]
        CS3["Recruitment agencies"]
    end
    
    subgraph CostStructure["COST STRUCTURE"]
        COST1["Cloud infrastructure"]
        COST2["AI/ML model training"]
        COST3["Development team"]
        COST4["Sales and marketing"]
    end
    
    subgraph RevenueStreams["REVENUE STREAMS"]
        REV1["SaaS subscription per user/month"]
        REV2["Enterprise licenses"]
        REV3["Premium AI features"]
        REV4["Integration marketplace"]
    end
    
    Problem --> Solution
    Solution --> KeyMetrics
    KeyMetrics --> UniqueValue
    UniqueValue --> UnfairAdvantage
    UnfairAdvantage --> Channels
    Channels --> CustomerSegments
    CustomerSegments --> RevenueStreams
    RevenueStreams --> CostStructure
```

### Lean Canvas Summary

**Problem**: HR departments struggle with manual, time-consuming recruitment processes, poor collaboration, difficulty finding quality candidates, and lack of data-driven insights.

**Solution**: AI-first ATS platform with automation, real-time collaboration, intelligent matching, and comprehensive analytics.

**Key Metrics**:
- Time-to-hire reduction (target: 50%)
- Cost-per-hire tracking
- Candidate quality scores
- User adoption and engagement rates

**Unique Value Proposition**: "The AI-first ATS that reduces hiring time by 50% while improving candidate quality through intelligent automation and real-time collaboration."

**Unfair Advantage**: Proprietary AI matching algorithm trained on millions of successful hiring decisions, continuously learning and improving.

**Channels**: Direct sales, HR consultancy partnerships, digital marketing, product demos, and free trial programs.

**Customer Segments**:
- Primary: Mid-size companies (100-1000 employees)
- Secondary: Fast-growing startups and recruitment agencies

**Cost Structure**: Cloud infrastructure, AI/ML development, engineering team, sales and marketing operations.

**Revenue Streams**:
- SaaS subscriptions (per user/month)
- Enterprise licenses with custom pricing
- Premium AI features (add-on)
- Integration marketplace (revenue share)

---

## 4. Main Use Cases

### Use Case 1: Post Job and Receive Applications

**Actors**: HR Manager, System

**Description**: An HR Manager creates a new job posting, publishes it to multiple channels, and the system automatically receives and processes incoming applications.

**Preconditions**:
- HR Manager is authenticated and has permission to create job postings
- Company has active subscription

**Main Flow**:
1. HR Manager navigates to "Create Job Posting"
2. System displays job posting form
3. HR Manager fills in job details (title, description, requirements, location, salary range)
4. HR Manager selects job posting channels (company career site, LinkedIn, Indeed, etc.)
5. HR Manager configures application form fields
6. HR Manager submits the job posting
7. System validates the job posting data
8. System publishes the job to selected channels
9. System creates a job record in the database
10. System sets up automated workflows for the job
11. Candidates apply through various channels
12. System receives applications and parses candidate data using AI
13. System creates candidate profiles automatically
14. System matches candidates to the job using AI scoring
15. System notifies HR Manager of new applications
16. System displays applications in the job's candidate pipeline

**Alternative Flows**:
- 7a. Validation fails: System displays error messages, HR Manager corrects and resubmits
- 12a. Application parsing fails: System flags for manual review, HR Manager can correct the data

**Postconditions**:
- Job posting is live on selected channels
- Applications are being received and processed
- Candidate pipeline is active for the job

**Use Case Diagram**:

```mermaid
sequenceDiagram
    participant HM as HR Manager
    participant UI as LTI UI
    participant API as LTI API
    participant AI as AI Engine
    participant DB as Database
    participant JB as Job Boards
    
    HM->>UI: Navigate to Create Job
    UI->>HM: Display job posting form
    HM->>UI: Fill job details
    HM->>UI: Select posting channels
    HM->>UI: Submit job posting
    UI->>API: POST /api/jobs
    API->>DB: Validate and save job
    DB-->>API: Job created
    API->>JB: Publish to channels
    JB-->>API: Confirmation
    API-->>UI: Job published successfully
    UI-->>HM: Success notification
    
    Note over JB,DB: Candidates apply through channels
    JB->>API: Application received
    API->>AI: Parse application data
    AI->>AI: Extract candidate info
    AI-->>API: Structured candidate data
    API->>DB: Create candidate profile
    API->>AI: Match candidate to job
    AI-->>API: Match score
    API->>DB: Link candidate to job
    API->>UI: New application notification
    UI-->>HM: Display new application
```

---

### Use Case 2: AI-Powered Candidate Screening and Matching

**Actors**: Recruiter, AI System, Hiring Manager

**Description**: The system automatically screens incoming applications, matches candidates to job requirements using AI, and presents ranked candidates to the recruiter and hiring manager for review.

**Preconditions**:
- Job posting exists and is active
- Applications have been received
- AI matching models are trained and available

**Main Flow**:
1. System receives new application
2. System extracts candidate information (resume parsing, profile data)
3. System retrieves job requirements and preferences
4. System calls AI matching service
5. AI service analyzes candidate skills, experience, education
6. AI service compares against job requirements
7. AI service calculates compatibility score (0-100)
8. AI service identifies strengths and gaps
9. System stores match results
10. System ranks candidate in job pipeline based on score
11. System notifies recruiter of new high-scoring candidate
12. Recruiter reviews candidate profile and match details
13. Recruiter can adjust ranking or add notes
14. Recruiter shares candidate with hiring manager
15. Hiring manager reviews candidate
16. Hiring manager provides feedback or requests interview

**Alternative Flows**:
- 5a. Insufficient candidate data: System flags for manual review, recruiter can request additional information
- 12a. Recruiter disagrees with AI score: Recruiter can override ranking and provide reasoning
- 15a. Hiring manager rejects: System learns from rejection, updates model preferences

**Postconditions**:
- Candidate is ranked in job pipeline
- Match score and analysis are stored
- Recruiter and hiring manager have visibility into candidate

**Use Case Diagram**:

```mermaid
sequenceDiagram
    participant App as Application
    participant API as LTI API
    participant Parser as Resume Parser
    participant AI as AI Matching Engine
    participant DB as Database
    participant Rec as Recruiter
    participant HM as Hiring Manager
    
    App->>API: New application received
    API->>Parser: Parse resume/document
    Parser-->>API: Extracted candidate data
    API->>DB: Store candidate profile
    API->>AI: Request candidate matching
    AI->>DB: Retrieve job requirements
    DB-->>AI: Job data
    AI->>AI: Analyze skills/experience
    AI->>AI: Calculate compatibility score
    AI->>AI: Identify strengths/gaps
    AI-->>API: Match results (score, analysis)
    API->>DB: Store match data
    API->>Rec: Notify new candidate
    Rec->>API: Review candidate
    API->>DB: Retrieve candidate + match
    DB-->>API: Candidate data
    API-->>Rec: Display candidate + AI analysis
    Rec->>API: Share with hiring manager
    API->>HM: Notify candidate shared
    HM->>API: Review candidate
    API-->>HM: Display candidate profile
    HM->>API: Request interview or reject
    API->>AI: Update model (if rejected)
    API->>DB: Update candidate status
```

---

### Use Case 3: Collaborative Interview Scheduling and Feedback

**Actors**: Recruiter, Hiring Manager, Candidate, System

**Description**: Recruiter and hiring manager collaborate to schedule interviews with candidates, collect feedback, and make hiring decisions, all within the LTI platform.

**Preconditions**:
- Candidate has been shortlisted
- Recruiter and hiring manager have access to the candidate
- Calendar integrations are configured

**Main Flow**:
1. Hiring Manager requests interview with candidate
2. System notifies recruiter of interview request
3. Recruiter opens interview scheduling interface
4. System retrieves candidate availability preferences
5. System retrieves hiring manager's calendar
6. System retrieves recruiter's calendar
7. System suggests available time slots using AI
8. Recruiter selects preferred time slot
9. System sends interview invitation to candidate via email
10. Candidate receives invitation and confirms or suggests alternative time
11. System updates interview schedule
12. System sends calendar invites to all participants
13. System sends reminder notifications (24h, 1h before)
14. Interview takes place (in-person or video)
15. After interview, system prompts hiring manager for feedback
16. Hiring manager submits interview feedback and rating
17. System notifies recruiter of feedback submission
18. Recruiter reviews feedback
19. Recruiter can request additional interviews or make decision
20. If approved, recruiter initiates offer process
21. System logs all activities in candidate timeline

**Alternative Flows**:
- 10a. Candidate declines: System suggests alternative times, recruiter can reschedule
- 10b. Candidate doesn't respond: System sends reminder, recruiter can follow up manually
- 15a. Multiple interviewers: System collects feedback from all interviewers and aggregates
- 19a. Additional interviews needed: System creates new interview request, flow continues from step 1

**Postconditions**:
- Interview is scheduled and confirmed
- All participants have calendar invites
- Interview feedback is collected and stored
- Candidate timeline is updated with all activities

**Use Case Diagram**:

```mermaid
sequenceDiagram
    participant HM as Hiring Manager
    participant Rec as Recruiter
    participant System as LTI System
    participant Cal as Calendar Service
    participant Email as Email Service
    participant Cand as Candidate
    participant DB as Database
    
    HM->>System: Request interview
    System->>Rec: Notify interview request
    Rec->>System: Open scheduling
    System->>Cal: Get HM availability
    System->>Cal: Get Recruiter availability
    Cal-->>System: Available slots
    System->>System: AI suggests optimal times
    System-->>Rec: Display time options
    Rec->>System: Select time slot
    System->>Email: Send invitation to candidate
    Email->>Cand: Interview invitation
    Cand->>Email: Confirm or suggest alternative
    Email->>System: Candidate response
    System->>Cal: Create calendar events
    Cal-->>System: Events created
    System->>Email: Send calendar invites
    System->>System: Schedule reminders
    
    Note over System,Cand: Interview takes place
    
    System->>HM: Request feedback
    HM->>System: Submit feedback + rating
    System->>DB: Store feedback
    System->>Rec: Notify feedback received
    Rec->>System: Review feedback
    Rec->>System: Make decision (approve/reject/more interviews)
    System->>DB: Update candidate status
    System->>System: Update candidate timeline
```

---

## 5. Data Model

### Entity Relationship Diagram

```mermaid
erDiagram
    COMPANY ||--o{ USER : employs
    COMPANY ||--o{ JOB : posts
    COMPANY ||--o{ DEPARTMENT : has
    
    USER ||--o{ JOB : creates
    USER ||--o{ INTERVIEW : conducts
    USER ||--o{ FEEDBACK : provides
    USER ||--o{ NOTE : writes
    
    JOB ||--o{ APPLICATION : receives
    JOB ||--o{ REQUIREMENT : has
    JOB ||--o{ INTERVIEW : schedules
    
    CANDIDATE ||--o{ APPLICATION : submits
    CANDIDATE ||--o{ INTERVIEW : attends
    CANDIDATE ||--o{ DOCUMENT : uploads
    CANDIDATE ||--o{ SKILL : has
    
    APPLICATION ||--|| MATCH_SCORE : has
    APPLICATION ||--o{ INTERVIEW : leads_to
    APPLICATION ||--o{ STATUS_HISTORY : has
    
    INTERVIEW ||--o{ FEEDBACK : collects
    INTERVIEW ||--|| INTERVIEW_SLOT : uses
    
    JOB ||--o{ POSTING_CHANNEL : published_to
    POSTING_CHANNEL ||--|| CHANNEL : references
    
    COMPANY {
        uuid id PK
        string name
        string domain
        string subscription_tier
        datetime created_at
        datetime updated_at
    }
    
    USER {
        uuid id PK
        uuid company_id FK
        string email
        string first_name
        string last_name
        string role
        string department
        json permissions
        boolean is_active
        datetime created_at
    }
    
    JOB {
        uuid id PK
        uuid company_id FK
        uuid created_by_user_id FK
        string title
        text description
        string location
        string employment_type
        decimal salary_min
        decimal salary_max
        string status
        datetime posted_at
        datetime closed_at
        datetime created_at
    }
    
    CANDIDATE {
        uuid id PK
        string email
        string first_name
        string last_name
        string phone
        text resume_text
        string resume_url
        json skills
        json experience
        json education
        string linkedin_url
        string source
        datetime created_at
        datetime updated_at
    }
    
    APPLICATION {
        uuid id PK
        uuid job_id FK
        uuid candidate_id FK
        string status
        string stage
        datetime applied_at
        datetime updated_at
    }
    
    MATCH_SCORE {
        uuid id PK
        uuid application_id FK
        decimal overall_score
        decimal skills_score
        decimal experience_score
        decimal education_score
        decimal culture_fit_score
        json strengths
        json gaps
        datetime calculated_at
    }
    
    INTERVIEW {
        uuid id PK
        uuid application_id FK
        uuid scheduled_by_user_id FK
        uuid interview_slot_id FK
        string type
        string format
        string status
        text notes
        datetime scheduled_at
        datetime completed_at
        string meeting_link
    }
    
    INTERVIEW_SLOT {
        uuid id PK
        uuid interview_id FK
        datetime start_time
        datetime end_time
        string timezone
        string location
        boolean is_confirmed
    }
    
    FEEDBACK {
        uuid id PK
        uuid interview_id FK
        uuid provided_by_user_id FK
        decimal rating
        text comments
        json evaluation_criteria
        string recommendation
        datetime submitted_at
    }
    
    REQUIREMENT {
        uuid id PK
        uuid job_id FK
        string type
        string name
        string level
        boolean is_required
        int weight
    }
    
    SKILL {
        uuid id PK
        uuid candidate_id FK
        string name
        string category
        int years_experience
        string proficiency_level
    }
    
    DOCUMENT {
        uuid id PK
        uuid candidate_id FK
        string type
        string filename
        string url
        int size_bytes
        datetime uploaded_at
    }
    
    NOTE {
        uuid id PK
        uuid user_id FK
        uuid candidate_id FK
        uuid application_id FK
        text content
        boolean is_private
        datetime created_at
    }
    
    STATUS_HISTORY {
        uuid id PK
        uuid application_id FK
        string old_status
        string new_status
        uuid changed_by_user_id FK
        text reason
        datetime changed_at
    }
    
    POSTING_CHANNEL {
        uuid id PK
        uuid job_id FK
        uuid channel_id FK
        string external_job_id
        string status
        datetime posted_at
        datetime expires_at
    }
    
    CHANNEL {
        uuid id PK
        string name
        string type
        string api_endpoint
        json configuration
        boolean is_active
    }
    
    DEPARTMENT {
        uuid id PK
        uuid company_id FK
        string name
        uuid manager_user_id FK
    }
```

### Entity Descriptions

#### Company
- **Purpose**: Represents organizations using the LTI system
- **Key Attributes**:
    - `id` (UUID, PK): Unique identifier
    - `name` (String): Company name
    - `domain` (String): Company email domain for user validation
    - `subscription_tier` (String): Subscription level (Basic, Professional, Enterprise)

#### User
- **Purpose**: Represents all users of the system (recruiters, hiring managers, HR admins)
- **Key Attributes**:
    - `id` (UUID, PK): Unique identifier
    - `company_id` (UUID, FK): Associated company
    - `email` (String): User email (unique)
    - `role` (String): User role (recruiter, hiring_manager, admin, etc.)
    - `permissions` (JSON): Fine-grained permissions

#### Job
- **Purpose**: Represents job postings and requisitions
- **Key Attributes**:
    - `id` (UUID, PK): Unique identifier
    - `title` (String): Job title
    - `description` (Text): Full job description
    - `status` (String): open, closed, draft, on_hold
    - `posted_at` (DateTime): When job was published

#### Candidate
- **Purpose**: Represents job applicants and potential candidates
- **Key Attributes**:
    - `id` (UUID, PK): Unique identifier
    - `email` (String): Candidate email
    - `resume_text` (Text): Parsed resume content for AI analysis
    - `skills` (JSON): Array of skills with proficiency levels
    - `experience` (JSON): Work experience details
    - `source` (String): How candidate was found (job_board, referral, etc.)

#### Application
- **Purpose**: Links candidates to specific job postings
- **Key Attributes**:
    - `id` (UUID, PK): Unique identifier
    - `job_id` (UUID, FK): Associated job
    - `candidate_id` (UUID, FK): Associated candidate
    - `status` (String): applied, screening, interview, offer, hired, rejected
    - `stage` (String): Current stage in pipeline

#### Match_Score
- **Purpose**: Stores AI-generated compatibility scores between candidates and jobs
- **Key Attributes**:
    - `id` (UUID, PK): Unique identifier
    - `application_id` (UUID, FK): Associated application
    - `overall_score` (Decimal): Overall compatibility (0-100)
    - `skills_score`, `experience_score`, `education_score`, `culture_fit_score` (Decimal): Component scores
    - `strengths` (JSON): Array of candidate strengths
    - `gaps` (JSON): Array of identified gaps

#### Interview
- **Purpose**: Manages interview scheduling and execution
- **Key Attributes**:
    - `id` (UUID, PK): Unique identifier
    - `application_id` (UUID, FK): Associated application
    - `type` (String): phone, video, in_person, panel
    - `status` (String): scheduled, confirmed, completed, cancelled
    - `meeting_link` (String): Video call URL if applicable

#### Feedback
- **Purpose**: Stores interview feedback and evaluations
- **Key Attributes**:
    - `id` (UUID, PK): Unique identifier
    - `interview_id` (UUID, FK): Associated interview
    - `provided_by_user_id` (UUID, FK): User who provided feedback
    - `rating` (Decimal): Overall rating (1-5)
    - `recommendation` (String): hire, reject, maybe, strong_hire

#### Requirement
- **Purpose**: Defines job requirements for AI matching
- **Key Attributes**:
    - `id` (UUID, PK): Unique identifier
    - `job_id` (UUID, FK): Associated job
    - `type` (String): skill, experience, education, certification
    - `name` (String): Requirement name
    - `level` (String): Required proficiency level
    - `weight` (Integer): Importance weight for matching algorithm

### Relationships

1. **Company → User** (1:N): A company employs multiple users
2. **Company → Job** (1:N): A company posts multiple jobs
3. **User → Job** (1:N): A user can create multiple jobs
4. **Job → Application** (1:N): A job receives multiple applications
5. **Candidate → Application** (1:N): A candidate can apply to multiple jobs
6. **Application → Match_Score** (1:1): Each application has one match score
7. **Application → Interview** (1:N): An application can have multiple interviews
8. **Interview → Feedback** (1:N): An interview collects multiple feedback entries
9. **User → Interview** (1:N): A user can conduct multiple interviews
10. **User → Feedback** (1:N): A user can provide multiple feedback entries
11. **Job → Posting_Channel** (1:N): A job can be posted to multiple channels
12. **Application → Status_History** (1:N): Tracks all status changes for an application

---

## 6. High-Level System Design

### Architecture Overview

LTI is built using a modern microservices architecture with a clear separation of concerns, enabling scalability, maintainability, and independent deployment of services. The system follows cloud-native principles and is designed to handle high volumes of concurrent users and applications.

### Core Architectural Principles

1. **Microservices Architecture**: Independent, loosely coupled services that can be developed, deployed, and scaled independently
2. **API-First Design**: All functionality exposed through well-defined RESTful APIs
3. **Event-Driven Communication**: Asynchronous event processing for non-critical operations
4. **Cloud-Native**: Built for cloud deployment with auto-scaling and high availability
5. **AI/ML Integration**: Dedicated services for AI-powered features with model serving infrastructure
6. **Security by Design**: Authentication, authorization, and data encryption at every layer

### System Components

#### 6.1 Frontend Layer
- **Web Application**: React-based single-page application (SPA) for desktop and tablet users
- **Mobile Application**: React Native app for iOS and Android
- **Responsive Design**: Adaptive UI that works across all device sizes

#### 6.2 API Gateway
- **Purpose**: Single entry point for all client requests
- **Functions**:
    - Request routing to appropriate microservices
    - Authentication and authorization
    - Rate limiting and throttling
    - Request/response transformation
    - API versioning

#### 6.3 Core Microservices

**User Management Service**
- User authentication and authorization
- Profile management
- Permission management
- Session management

**Job Management Service**
- Job CRUD operations
- Job posting management
- Job status workflows
- Requirement management

**Candidate Management Service**
- Candidate profile management
- Resume parsing and storage
- Document management
- Candidate search and filtering

**Application Management Service**
- Application lifecycle management
- Application status tracking
- Pipeline management
- Application history

**Matching Service (AI)**
- Candidate-job matching algorithms
- Score calculation
- Recommendation engine
- Model training and inference

**Interview Management Service**
- Interview scheduling
- Calendar integration
- Interview slot management
- Reminder notifications

**Collaboration Service**
- Real-time messaging
- Notes and comments
- Activity feeds
- Notifications

**Integration Service**
- External API integrations (job boards, calendars, email)
- Webhook management
- Data synchronization
- Integration configuration

**Analytics Service**
- Metrics calculation
- Report generation
- Dashboard data aggregation
- Predictive analytics

#### 6.4 Supporting Infrastructure

**Message Queue (Event Bus)**
- Asynchronous communication between services
- Event publishing and subscription
- Event sourcing for audit trails

**Database Layer**
- **Primary Database**: PostgreSQL for transactional data
- **Document Store**: MongoDB for flexible schema data (resumes, parsed data)
- **Cache**: Redis for session management and frequently accessed data
- **Search Engine**: Elasticsearch for full-text search capabilities

**File Storage**
- Object storage (S3-compatible) for resumes, documents, and media files
- CDN for fast content delivery

**AI/ML Infrastructure**
- Model training pipeline
- Model serving infrastructure
- Feature store for ML features
- Model versioning and A/B testing

**Notification Service**
- Email notifications
- SMS notifications (optional)
- Push notifications for mobile
- In-app notifications

### High-Level Architecture Diagram

```mermaid
graph TB
    subgraph Clients["Client Layer"]
        Web["Web App<br/>(React)"]
        Mobile["Mobile App<br/>(React Native)"]
    end
    
    subgraph Gateway["API Gateway"]
        AG["API Gateway<br/>(Kong/AWS API Gateway)"]
    end
    
    subgraph Services["Microservices Layer"]
        UserSvc["User Management<br/>Service"]
        JobSvc["Job Management<br/>Service"]
        CandidateSvc["Candidate Management<br/>Service"]
        AppSvc["Application Management<br/>Service"]
        MatchSvc["Matching Service<br/>(AI)"]
        InterviewSvc["Interview Management<br/>Service"]
        CollabSvc["Collaboration Service"]
        IntSvc["Integration Service"]
        AnalyticsSvc["Analytics Service"]
    end
    
    subgraph Infrastructure["Infrastructure Layer"]
        MQ["Message Queue<br/>(RabbitMQ/Kafka)"]
        PG["PostgreSQL<br/>(Primary DB)"]
        Mongo["MongoDB<br/>(Document Store)"]
        Redis["Redis<br/>(Cache)"]
        ES["Elasticsearch<br/>(Search)"]
        S3["Object Storage<br/>(S3)"]
    end
    
    subgraph AI["AI/ML Infrastructure"]
        MLTrain["Model Training<br/>Pipeline"]
        MLServe["Model Serving<br/>(TensorFlow Serving)"]
        FeatureStore["Feature Store"]
    end
    
    subgraph External["External Services"]
        JobBoards["Job Boards<br/>(LinkedIn, Indeed)"]
        Calendar["Calendar APIs<br/>(Google, Outlook)"]
        Email["Email Service<br/>(SendGrid)"]
        Notif["Notification Service"]
    end
    
    Web --> AG
    Mobile --> AG
    AG --> UserSvc
    AG --> JobSvc
    AG --> CandidateSvc
    AG --> AppSvc
    AG --> MatchSvc
    AG --> InterviewSvc
    AG --> CollabSvc
    AG --> IntSvc
    AG --> AnalyticsSvc
    
    UserSvc --> PG
    UserSvc --> Redis
    JobSvc --> PG
    CandidateSvc --> PG
    CandidateSvc --> Mongo
    CandidateSvc --> S3
    AppSvc --> PG
    MatchSvc --> PG
    MatchSvc --> FeatureStore
    MatchSvc --> MLServe
    InterviewSvc --> PG
    InterviewSvc --> Calendar
    CollabSvc --> PG
    CollabSvc --> MQ
    IntSvc --> JobBoards
    IntSvc --> Calendar
    AnalyticsSvc --> PG
    AnalyticsSvc --> ES
    
    Services --> MQ
    MQ --> Services
    
    MLServe --> MatchSvc
    MLTrain --> FeatureStore
    FeatureStore --> MLServe
    
    IntSvc --> Email
    InterviewSvc --> Notif
    CollabSvc --> Notif
    Notif --> Email
```

### Technology Stack

**Frontend**:
- React 18+ with TypeScript
- React Native for mobile
- Redux for state management
- Material-UI / Ant Design for components

**Backend**:
- Node.js with Express (TypeScript) for most services
- Python (FastAPI) for AI/ML services
- Go for high-performance services (matching engine)

**Databases**:
- PostgreSQL 15+ for primary data
- MongoDB for document storage
- Redis for caching and sessions
- Elasticsearch for search

**Infrastructure**:
- Docker containers
- Kubernetes for orchestration
- AWS / Azure / GCP cloud platform
- Terraform for infrastructure as code

**AI/ML**:
- TensorFlow / PyTorch for model training
- TensorFlow Serving for model inference
- scikit-learn for traditional ML
- spaCy / NLTK for NLP

**Communication**:
- REST APIs for synchronous communication
- RabbitMQ / Apache Kafka for asynchronous messaging
- WebSockets for real-time collaboration
- gRPC for inter-service communication (optional)

### Data Flow Example: New Application Processing

1. **Application Received**: Candidate submits application through job board or career site
2. **Integration Service**: Receives webhook/API call from external source
3. **Candidate Service**: Creates or updates candidate profile, stores resume in S3
4. **Resume Parser**: Extracts structured data from resume (async via message queue)
5. **Matching Service**: Retrieves job requirements and candidate data
6. **AI Engine**: Calculates match score using ML models
7. **Application Service**: Creates application record with match score
8. **Notification Service**: Sends notifications to recruiters
9. **Analytics Service**: Updates metrics (async)
10. **Frontend**: Displays new application in recruiter dashboard

### Scalability Considerations

- **Horizontal Scaling**: All services are stateless and can be scaled horizontally
- **Database Sharding**: PostgreSQL can be sharded by company_id for multi-tenancy
- **Caching Strategy**: Aggressive caching of frequently accessed data (job listings, candidate profiles)
- **CDN**: Static assets and documents served via CDN
- **Load Balancing**: Multiple instances behind load balancers
- **Auto-scaling**: Kubernetes HPA based on CPU, memory, and request metrics

### Security Measures

- **Authentication**: OAuth 2.0 / JWT tokens
- **Authorization**: Role-based access control (RBAC) with fine-grained permissions
- **Data Encryption**: TLS in transit, encryption at rest
- **API Security**: Rate limiting, input validation, SQL injection prevention
- **Audit Logging**: All critical operations logged for compliance
- **Data Privacy**: GDPR/CCPA compliance, data anonymization options

---

## 7. C4 Diagram - Matching Service Component

### Component Deep Dive: AI Matching Service

The Matching Service is one of the most critical and complex components of LTI, responsible for intelligently matching candidates to job postings using machine learning algorithms. This service differentiates LTI from traditional ATS systems.

### Context Level (C4 - Level 1)

```mermaid
graph TB
    subgraph External["External Systems"]
        JobBoards["Job Boards"]
        CareerSite["Career Site"]
    end
    
    subgraph LTI["LTI System"]
        Frontend["Web/Mobile Frontend"]
        APIGateway["API Gateway"]
        CandidateSvc["Candidate Service"]
        JobSvc["Job Service"]
        MatchSvc["Matching Service"]
        AppSvc["Application Service"]
    end
    
    subgraph Users["Users"]
        Recruiter["Recruiter"]
        HM["Hiring Manager"]
    end
    
    JobBoards --> APIGateway
    CareerSite --> APIGateway
    Recruiter --> Frontend
    HM --> Frontend
    Frontend --> APIGateway
    APIGateway --> CandidateSvc
    APIGateway --> JobSvc
    APIGateway --> MatchSvc
    APIGateway --> AppSvc
    CandidateSvc --> MatchSvc
    JobSvc --> MatchSvc
    MatchSvc --> AppSvc
```

### Container Level (C4 - Level 2)

```mermaid
graph TB
    subgraph MatchService["Matching Service"]
        API["Matching API<br/>(REST)"]
        Orchestrator["Matching Orchestrator"]
        ScoreEngine["Score Calculation Engine"]
        FeatureExtractor["Feature Extractor"]
        ModelServer["ML Model Server"]
    end
    
    subgraph Data["Data Stores"]
        PG["PostgreSQL<br/>(Job/Candidate Data)"]
        FeatureStore["Feature Store<br/>(Redis)"]
        ModelStore["Model Registry<br/>(S3)"]
    end
    
    subgraph External["External Services"]
        CandidateSvc["Candidate Service"]
        JobSvc["Job Service"]
        AppSvc["Application Service"]
    end
    
    CandidateSvc --> API
    JobSvc --> API
    API --> Orchestrator
    Orchestrator --> FeatureExtractor
    Orchestrator --> ScoreEngine
    FeatureExtractor --> PG
    FeatureExtractor --> FeatureStore
    ScoreEngine --> ModelServer
    ModelServer --> ModelStore
    ScoreEngine --> FeatureStore
    Orchestrator --> AppSvc
```

### Component Level (C4 - Level 3)

```mermaid
graph TB
    subgraph MatchingAPI["Matching API"]
        RESTController["REST Controller"]
        RequestValidator["Request Validator"]
        ResponseFormatter["Response Formatter"]
    end
    
    subgraph Orchestrator["Matching Orchestrator"]
        MatchCoordinator["Match Coordinator"]
        PipelineManager["Pipeline Manager"]
        CacheManager["Cache Manager"]
    end
    
    subgraph FeatureExtraction["Feature Extraction"]
        ResumeParser["Resume Parser"]
        JobAnalyzer["Job Analyzer"]
        SkillMatcher["Skill Matcher"]
        ExperienceCalculator["Experience Calculator"]
    end
    
    subgraph Scoring["Scoring Engine"]
        ScoreCalculator["Score Calculator"]
        WeightManager["Weight Manager"]
        RuleEngine["Rule Engine"]
    end
    
    subgraph ML["ML Model Server"]
        ModelLoader["Model Loader"]
        InferenceEngine["Inference Engine"]
        ModelVersionManager["Model Version Manager"]
    end
    
    subgraph DataAccess["Data Access Layer"]
        CandidateRepo["Candidate Repository"]
        JobRepo["Job Repository"]
        FeatureRepo["Feature Repository"]
    end
    
    RESTController --> RequestValidator
    RequestValidator --> MatchCoordinator
    MatchCoordinator --> PipelineManager
    PipelineManager --> CacheManager
    PipelineManager --> ResumeParser
    PipelineManager --> JobAnalyzer
    ResumeParser --> SkillMatcher
    ResumeParser --> ExperienceCalculator
    JobAnalyzer --> SkillMatcher
    SkillMatcher --> ScoreCalculator
    ExperienceCalculator --> ScoreCalculator
    ScoreCalculator --> WeightManager
    ScoreCalculator --> RuleEngine
    ScoreCalculator --> InferenceEngine
    InferenceEngine --> ModelLoader
    ModelLoader --> ModelVersionManager
    ResumeParser --> CandidateRepo
    JobAnalyzer --> JobRepo
    ScoreCalculator --> FeatureRepo
    PipelineManager --> ResponseFormatter
    ResponseFormatter --> RESTController
```

### Detailed Component Description

#### Matching API
- **REST Controller**: Handles HTTP requests for matching operations
    - `POST /api/matching/match` - Match candidate to job
    - `GET /api/matching/scores/{application_id}` - Get match score details
    - `POST /api/matching/batch-match` - Batch matching for multiple candidates
- **Request Validator**: Validates input data, ensures required fields are present
- **Response Formatter**: Formats match results into standardized JSON responses

#### Matching Orchestrator
- **Match Coordinator**: Coordinates the entire matching process, manages workflow
- **Pipeline Manager**: Manages the matching pipeline stages (extraction → scoring → ranking)
- **Cache Manager**: Caches frequently accessed data (job requirements, candidate features) to improve performance

#### Feature Extraction
- **Resume Parser**: Extracts structured data from resumes (skills, experience, education)
- **Job Analyzer**: Analyzes job descriptions to extract requirements and preferences
- **Skill Matcher**: Matches candidate skills to job requirements using semantic similarity
- **Experience Calculator**: Calculates years of experience and relevance to job requirements

#### Scoring Engine
- **Score Calculator**: Combines multiple scoring components into overall match score
- **Weight Manager**: Manages weights for different scoring components (configurable per job)
- **Rule Engine**: Applies business rules (e.g., required skills, minimum experience)

#### ML Model Server
- **Model Loader**: Loads trained ML models from model registry
- **Inference Engine**: Runs inference on candidate-job pairs using loaded models
- **Model Version Manager**: Manages model versions, supports A/B testing and gradual rollouts

#### Data Access Layer
- **Candidate Repository**: Accesses candidate data from database
- **Job Repository**: Accesses job and requirement data
- **Feature Repository**: Stores and retrieves extracted features for caching

### Matching Algorithm Flow

1. **Request Received**: API receives match request with candidate_id and job_id
2. **Data Retrieval**: Orchestrator retrieves candidate and job data from repositories
3. **Cache Check**: Checks if features are already cached
4. **Feature Extraction**:
    - Extracts candidate features (skills, experience, education)
    - Extracts job requirements and preferences
5. **Feature Matching**: Compares candidate features to job requirements
6. **ML Inference**: Runs candidate-job pair through ML models for prediction
7. **Score Calculation**: Combines rule-based scores with ML predictions
8. **Weight Application**: Applies configurable weights to different components
9. **Final Score**: Calculates overall match score (0-100)
10. **Gap Analysis**: Identifies strengths and gaps
11. **Response**: Returns match score, analysis, and recommendations

### Technology Choices

- **Language**: Python (FastAPI) for ML integration and data processing
- **ML Framework**: TensorFlow for deep learning models, scikit-learn for traditional ML
- **NLP**: spaCy for text processing, sentence-transformers for semantic similarity
- **Caching**: Redis for feature caching
- **Model Serving**: TensorFlow Serving or TorchServe
- **Feature Store**: Redis or dedicated feature store (Feast)

### Performance Considerations

- **Caching**: Aggressive caching of job requirements and candidate features
- **Batch Processing**: Supports batch matching for efficiency
- **Async Processing**: Non-critical features extracted asynchronously
- **Model Optimization**: Models optimized for inference speed (quantization, pruning)
- **Horizontal Scaling**: Multiple instances can run in parallel

---

## Conclusion

This document provides a comprehensive design for the LTI Applicant Tracking System, covering business strategy, functional requirements, use cases, data modeling, and technical architecture. The system is designed to be scalable, maintainable, and capable of delivering on LTI's value proposition of AI-powered, collaborative, and efficient talent acquisition.

The architecture supports:
- High scalability through microservices and cloud-native design
- AI-powered features through dedicated ML infrastructure
- Real-time collaboration through modern communication patterns
- Extensive integrations through a dedicated integration service
- Data-driven insights through comprehensive analytics

Future iterations can expand on:
- Advanced AI features (predictive analytics, chatbot interviews)
- Enhanced collaboration tools (video interviews, collaborative evaluation)
- Expanded integrations (more job boards, HRIS systems)
- Mobile-first features (candidate mobile app)
- White-label solutions for recruitment agencies


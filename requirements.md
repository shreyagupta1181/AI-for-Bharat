# Requirements Document: NyayMitra - Justice Companion

## Introduction

NyayMitra is a WhatsApp-based AI legal literacy assistant designed to help India's underserved populations understand their constitutional rights and navigate the justice system. The system addresses the critical gap where 480,000 undertrials exist in the Indian judicial system (76% from economically weaker sections), 80% of citizens are unaware of basic legal rights, and there is only 1 legal aid lawyer per 80,000 eligible citizens.

The system provides multilingual conversational AI to help undertrials, legal aid seekers, and rural citizens access legal information, check eligibility for free legal aid, understand court documents, and locate legal services authorities.

## Glossary

- **NyayMitra_System**: The complete WhatsApp-based AI legal literacy assistant
- **User**: An individual interacting with the system via WhatsApp (undertrial, legal aid seeker, rural citizen, advocate, NGO worker)
- **Legal_Aid_Checker**: Component that validates eligibility for free legal aid based on NALSA criteria
- **Rights_Explainer**: Component that simplifies IPC/CrPC sections to 5th-grade reading level
- **Document_Scanner**: Component that processes court documents via OCR and explains content
- **DLSA_Locator**: Component that finds nearest District Legal Services Authority office
- **Rights_Card_Generator**: Component that creates personalized rights summaries
- **RAG_Pipeline**: Retrieval-Augmented Generation pipeline for legal content retrieval
- **Intent_Classifier**: Component that routes user queries to appropriate handlers
- **Message_Handler**: Component that processes and responds to WhatsApp messages
- **NALSA**: National Legal Services Authority
- **DLSA**: District Legal Services Authority
- **IPC**: Indian Penal Code
- **CrPC**: Code of Criminal Procedure
- **OCR_Engine**: Optical Character Recognition engine (AWS Textract)
- **LLM**: Large Language Model (AWS Bedrock Claude 3.5 Sonnet)
- **Vector_Database**: Amazon OpenSearch with k-NN for semantic search
- **Session_Manager**: Component that maintains conversation context
- **Admin_Dashboard**: Web interface for monitoring and configuration

## Measurability Definitions

- **Normal load**: 50 queries per minute
- **High load**: 100-200 queries per minute
- **Intent classification accuracy**: Percentage of correctly classified queries in test dataset of 500+ labeled queries
- **Query resolution rate**: Percentage of queries resolved without human intervention
- **User satisfaction**: 5-star rating collected via optional post-interaction survey

## Requirements

### Requirement 1: WhatsApp Message Processing

**User Story:** As a user, I want to send messages to NyayMitra via WhatsApp, so that I can access legal information using a familiar platform.

#### Acceptance Criteria

1. WHEN a user sends a text message to the NyayMitra WhatsApp number, THE Message_Handler SHALL receive and process the message within 5 seconds
2. WHEN a Twilio webhook delivers a message, THE Message_Handler SHALL validate the webhook signature before processing
3. WHEN the webhook signature is invalid, THE Message_Handler SHALL reject the request and log the security event
4. WHEN a message is received, THE Session_Manager SHALL retrieve or create a conversation session for the user's phone number
5. THE Message_Handler SHALL support messages in Hindi and English languages

### Requirement 2: Legal Aid Eligibility Checking

**User Story:** As a legal aid seeker, I want to check if I qualify for free legal aid, so that I can understand my eligibility without visiting a DLSA office.

#### Acceptance Criteria

1. WHEN a user requests eligibility checking, THE Legal_Aid_Checker SHALL prompt for monthly income and location type (urban/rural)
2. WHEN a user provides monthly income and urban location, THE Legal_Aid_Checker SHALL compare income against the urban threshold of 25,000 rupees per month
3. WHEN a user provides monthly income and rural location, THE Legal_Aid_Checker SHALL compare income against the rural threshold of 8,333 rupees per month
4. WHEN income is at or below the applicable threshold, THE Legal_Aid_Checker SHALL return an eligibility confirmation with next steps
5. WHEN income exceeds the applicable threshold, THE Legal_Aid_Checker SHALL return ineligibility information with alternative resources
6. THE Legal_Aid_Checker SHALL include NALSA guidelines reference in all eligibility responses
7. WHEN providing eligibility results, THE Legal_Aid_Checker SHALL include a clickable phone number for the nearest DLSA office
8. WHEN user is ineligible, THE Legal_Aid_Checker SHALL provide at least 2 alternative resources (law college clinics, reduced-fee lawyers)

### Requirement 3: Legal Rights Explanation

**User Story:** As a user, I want to understand IPC and CrPC sections in simple language, so that I can comprehend my legal rights without legal training.

#### Acceptance Criteria

1. WHEN a user queries about an IPC or CrPC section, THE Rights_Explainer SHALL retrieve the section content from the Vector_Database
2. WHEN section content is retrieved, THE Rights_Explainer SHALL simplify the explanation to 5th-grade reading comprehension level
3. THE Rights_Explainer SHALL provide explanations in the user's preferred language (Hindi or English)
4. WHEN explaining legal sections, THE Rights_Explainer SHALL include practical examples relevant to common situations
5. THE Rights_Explainer SHALL append a disclaimer stating "This is information only, not legal advice"
6. THE Rights_Explainer SHALL respond within 5 seconds for text-based queries

### Requirement 4: Court Document Scanning and Explanation

**User Story:** As a user, I want to upload court documents and receive simplified explanations, so that I can understand legal notices written in formal language.

#### Acceptance Criteria

1. WHEN a user sends an image message, THE Document_Scanner SHALL upload the image to S3 storage
2. WHEN an image is uploaded to S3, THE Document_Scanner SHALL invoke the OCR_Engine to extract text
3. WHEN the OCR_Engine completes text extraction, THE Document_Scanner SHALL parse the extracted content for key information
4. WHEN key information is parsed, THE Document_Scanner SHALL use the LLM to generate a simplified explanation
5. THE Document_Scanner SHALL complete the entire OCR and explanation process within 15 seconds
6. WHEN processing is complete, THE Document_Scanner SHALL send the simplified explanation to the user
7. THE Document_Scanner SHALL delete the uploaded image from S3 after 30 days
8. WHEN OCR extraction fails, THE Document_Scanner SHALL inform the user and request a clearer image
9. WHEN a user uploads a non-document image, THE Document_Scanner SHALL detect this and inform the user to upload court documents only
10. WHEN image file size exceeds 16MB, THE Document_Scanner SHALL inform the user and request a smaller file
11. THE Document_Scanner SHALL support JPG, PNG, and PDF formats only

### Requirement 5: DLSA Office Location

**User Story:** As a user, I want to find the nearest DLSA office, so that I can visit for in-person legal assistance.

#### Acceptance Criteria

1. WHEN a user requests DLSA location information, THE DLSA_Locator SHALL prompt for the user's city or district name
2. WHEN a user provides a location, THE DLSA_Locator SHALL search the database of 700+ DLSA offices
3. WHEN a matching DLSA office is found, THE DLSA_Locator SHALL return the office name, address, phone number, and operating hours
4. WHEN multiple offices match the location, THE DLSA_Locator SHALL return the closest office based on district matching
5. WHEN no matching office is found, THE DLSA_Locator SHALL suggest nearby districts with DLSA offices
6. THE DLSA_Locator SHALL respond within 3 seconds for location queries
7. WHEN providing DLSA contact information, THE DLSA_Locator SHALL format phone numbers as clickable WhatsApp links
8. WHEN no office exists in the user's district, THE DLSA_Locator SHALL provide contact for the nearest district office with distance information

### Requirement 6: Personalized Rights Card Generation

**User Story:** As a user, I want to receive a personalized summary of my rights based on my case type, so that I have quick reference information.

#### Acceptance Criteria

1. WHEN a user requests a rights card, THE Rights_Card_Generator SHALL prompt for case type (arrest, bail, domestic violence, etc.)
2. WHEN a case type is provided, THE Rights_Card_Generator SHALL retrieve relevant constitutional articles and legal sections
3. WHEN relevant content is retrieved, THE Rights_Card_Generator SHALL generate a personalized summary including applicable rights, procedures, and next steps
4. THE Rights_Card_Generator SHALL format the rights card for easy reading on mobile devices
5. THE Rights_Card_Generator SHALL include contact information for relevant legal aid services
6. THE Rights_Card_Generator SHALL deliver the rights card within 5 seconds
7. THE Rights_Card_Generator SHALL generate output as a downloadable PDF or shareable image
8. THE Rights_Card_Generator SHALL limit PDF file size to 500KB for easy WhatsApp sharing
9. THE Rights_Card_Generator SHALL include NyayMitra branding and disclaimer on generated cards

### Requirement 7: Intent Classification and Query Routing

**User Story:** As a user, I want the system to understand my questions and route them correctly, so that I receive relevant responses.

#### Acceptance Criteria

1. WHEN a user message is received, THE Intent_Classifier SHALL analyze the message content using the LLM
2. WHEN intent is classified, THE Intent_Classifier SHALL route the query to the appropriate handler (Legal_Aid_Checker, Rights_Explainer, Document_Scanner, DLSA_Locator, or Rights_Card_Generator)
3. THE Intent_Classifier SHALL achieve 90% or higher accuracy in query understanding
4. WHEN intent cannot be determined with confidence, THE Intent_Classifier SHALL ask clarifying questions
5. THE Intent_Classifier SHALL complete classification within 2 seconds
6. WHEN a query spans multiple intents, THE Intent_Classifier SHALL handle the primary intent first and offer to address secondary intents
7. THE Intent_Classifier SHALL measure accuracy against a labeled test dataset of 500+ queries
8. WHEN a malformed query is received (e.g., "Section ABC"), THE Intent_Classifier SHALL request clarification with examples

### Requirement 8: RAG Pipeline for Legal Content Retrieval

**User Story:** As a system component, I want to retrieve relevant legal content from the knowledge base, so that responses are accurate and grounded in authoritative sources.

#### Acceptance Criteria

1. WHEN a query requires legal content, THE RAG_Pipeline SHALL generate an embedding vector for the query
2. WHEN an embedding is generated, THE RAG_Pipeline SHALL perform k-NN search in the Vector_Database
3. WHEN search results are returned, THE RAG_Pipeline SHALL retrieve the top 3 most relevant documents
4. WHEN documents are retrieved, THE RAG_Pipeline SHALL provide them as context to the LLM for response generation
5. THE RAG_Pipeline SHALL complete retrieval and generation within 5 seconds
6. THE RAG_Pipeline SHALL include source citations in generated responses

### Requirement 9: Conversation Context Management

**User Story:** As a user, I want the system to remember our conversation, so that I don't have to repeat information.

#### Acceptance Criteria

1. WHEN a user sends a message, THE Session_Manager SHALL retrieve the conversation history for that user
2. THE Session_Manager SHALL maintain conversation context for up to 24 hours of inactivity
3. WHEN 24 hours pass without user activity, THE Session_Manager SHALL archive the conversation session
4. WHEN a new message arrives after session expiry, THE Session_Manager SHALL create a new session
5. THE Session_Manager SHALL store up to the last 10 message exchanges per session
6. THE Session_Manager SHALL provide conversation context to the Intent_Classifier and response generators
7. WHEN a user is mid-conversation in a multi-step flow, THE Session_Manager SHALL maintain the current step state
8. WHEN a conversation is interrupted, THE Session_Manager SHALL allow users to resume from the last step
9. THE Session_Manager SHALL track conversation state using a finite state machine for multi-step interactions

### Requirement 10: Data Security and Privacy

**User Story:** As a user, I want my personal information and legal queries to be protected, so that my privacy is maintained.

#### Acceptance Criteria

1. THE NyayMitra_System SHALL encrypt all data at rest using AES-256 encryption
2. THE NyayMitra_System SHALL encrypt all data in transit using TLS 1.2 or higher
3. WHEN storing phone numbers, THE NyayMitra_System SHALL hash them before database storage
4. WHEN storing court document images, THE NyayMitra_System SHALL delete them from S3 after 30 days
5. THE NyayMitra_System SHALL store API credentials and secrets in AWS Secrets Manager
6. WHEN logging user interactions, THE NyayMitra_System SHALL exclude personally identifiable information from logs
7. THE NyayMitra_System SHALL validate all Twilio webhook signatures before processing messages

### Requirement 11: Response Quality and Tone

**User Story:** As a user, I want to receive empathetic and respectful responses, so that I feel supported during difficult legal situations.

#### Acceptance Criteria

1. THE NyayMitra_System SHALL use formal respectful language (Hindi "aap" form, not "tum")
2. THE NyayMitra_System SHALL maintain an empathetic and supportive tone in all responses
3. WHEN generating responses, THE NyayMitra_System SHALL target 5th-grade reading comprehension level
4. THE NyayMitra_System SHALL keep individual messages to 160 characters when possible for readability
5. WHEN providing information, THE NyayMitra_System SHALL include actionable next steps
6. THE NyayMitra_System SHALL append appropriate disclaimers to legal information responses

### Requirement 12: System Performance and Scalability

**User Story:** As a system administrator, I want the system to handle multiple concurrent users reliably, so that all users receive timely responses.

#### Acceptance Criteria

1. THE NyayMitra_System SHALL support 100 concurrent users during MVP phase
2. THE NyayMitra_System SHALL respond to text queries within 5 seconds under normal load
3. THE NyayMitra_System SHALL process document scans within 15 seconds under normal load
4. THE NyayMitra_System SHALL maintain 99.5% uptime during MVP phase
5. WHEN system load exceeds capacity, THE NyayMitra_System SHALL queue requests and inform users of expected wait time
6. THE NyayMitra_System SHALL scale to support 10,000 concurrent users in production phase
7. THE NyayMitra_System SHALL define "normal load" as 50 queries per minute or less
8. WHEN response time exceeds SLA, THE NyayMitra_System SHALL log the incident for review

### Requirement 13: Admin Dashboard and Monitoring

**User Story:** As a system administrator, I want to monitor system usage and performance, so that I can ensure quality service delivery.

#### Acceptance Criteria

1. THE Admin_Dashboard SHALL display real-time metrics for active users, query volume, and response times
2. THE Admin_Dashboard SHALL show query type distribution across the five core features
3. THE Admin_Dashboard SHALL provide access to conversation logs with PII redacted
4. THE Admin_Dashboard SHALL display system health metrics including error rates and API latency
5. WHEN errors occur, THE Admin_Dashboard SHALL send alerts to administrators
6. THE Admin_Dashboard SHALL allow administrators to update legal content in the Vector_Database
7. THE Admin_Dashboard SHALL require authentication for all access
8. THE Admin_Dashboard SHALL allow administrators to manually update DLSA contact information
9. THE Admin_Dashboard SHALL provide content validation tools for legal database updates
10. THE Admin_Dashboard SHALL show user feedback and satisfaction ratings

### Requirement 14: Legal Content Database

**User Story:** As a system component, I want access to comprehensive legal content, so that I can provide accurate information to users.

#### Acceptance Criteria

1. THE Vector_Database SHALL contain all 511 IPC sections with simplified Hindi and English explanations
2. THE Vector_Database SHALL contain all 484 CrPC sections focusing on bail, arrest, and trial rights
3. THE Vector_Database SHALL contain special acts including Domestic Violence Act, POCSO, and SC/ST Act
4. THE Vector_Database SHALL contain constitutional rights from Articles 14, 19, 20, 21, and 22
5. THE Vector_Database SHALL contain NALSA guidelines and eligibility criteria
6. THE Vector_Database SHALL contain directory information for 700+ DLSA offices with contact details and coordinates
7. WHEN content is updated, THE Vector_Database SHALL regenerate embeddings for modified documents
8. WHEN content is added or updated, THE Vector_Database SHALL require administrator review and approval
9. THE Vector_Database SHALL maintain version history for all legal content updates
10. THE Vector_Database SHALL include metadata for content source, last update date, and reviewer

### Requirement 15: Error Handling and Graceful Degradation

**User Story:** As a user, I want to receive helpful messages when errors occur, so that I understand what went wrong and what to do next.

#### Acceptance Criteria

1. WHEN the LLM service is unavailable, THE NyayMitra_System SHALL inform the user and suggest trying again later
2. WHEN the OCR_Engine fails to extract text, THE Document_Scanner SHALL request a clearer image from the user
3. WHEN the Vector_Database is unreachable, THE NyayMitra_System SHALL provide cached responses for common queries
4. WHEN an unexpected error occurs, THE NyayMitra_System SHALL log the error details and send a user-friendly message
5. THE NyayMitra_System SHALL never expose technical error details to users
6. WHEN external services timeout, THE NyayMitra_System SHALL retry up to 3 times with exponential backoff
7. WHEN IPC/CrPC section number is not found, THE Rights_Explainer SHALL suggest similar section numbers
8. WHEN DLSA database has no office for a remote area, THE DLSA_Locator SHALL provide state-level NALSA contact information
9. THE NyayMitra_System SHALL implement circuit breaker pattern for external service failures

### Requirement 16: Language Detection and Preference Management

**User Story:** As a user, I want the system to detect and remember my language preference, so that I can communicate in my preferred language without repeatedly specifying it.

#### Acceptance Criteria

1. WHEN a user sends their first message, THE NyayMitra_System SHALL detect the language (Hindi or English) from the message content
2. WHEN language is detected, THE NyayMitra_System SHALL confirm the detected language with the user
3. WHEN user confirms language preference, THE Session_Manager SHALL persist the preference in the user's session
4. WHEN a user sends a message in a different language mid-conversation, THE NyayMitra_System SHALL ask if they want to switch languages
5. WHEN mixed-language input is detected, THE NyayMitra_System SHALL respond in the language of the majority of words
6. THE Session_Manager SHALL maintain language preference across conversation sessions for the same user

### Requirement 17: Infrastructure and Cost Constraints

**User Story:** As a system administrator, I want to deploy and manage infrastructure using AWS services within Free Tier limits, so that MVP costs remain minimal while maintaining production-ready practices.

#### Acceptance Criteria

1. THE NyayMitra_System SHALL use only AWS services for all infrastructure components
2. WHEN deploying MVP, THE NyayMitra_System SHALL operate within AWS Free Tier limits where possible
3. THE NyayMitra_System SHALL be deployable using Terraform infrastructure as code
4. WHEN infrastructure changes are made, THE NyayMitra_System SHALL require Terraform configuration updates
5. THE NyayMitra_System SHALL implement cost monitoring alerts for AWS service usage
6. WHEN costs exceed predefined thresholds, THE NyayMitra_System SHALL send alerts to administrators

### Requirement 18: First-Time User Onboarding

**User Story:** As a first-time user, I want to understand what NyayMitra can do and how to use it, so that I can quickly access the features I need.

#### Acceptance Criteria

1. WHEN a user interacts with NyayMitra for the first time, THE NyayMitra_System SHALL send a welcome message including privacy policy summary
2. WHEN welcome message is sent, THE NyayMitra_System SHALL display a main menu with 5 numbered options corresponding to core features
3. THE NyayMitra_System SHALL provide example queries for each of the 5 core features in the welcome message
4. WHEN a user sends "help" or "menu" at any time, THE NyayMitra_System SHALL display the main menu with feature options
5. THE NyayMitra_System SHALL allow users to select features by number or by typing their query naturally
6. WHEN a user selects a numbered option, THE Intent_Classifier SHALL route to the corresponding feature handler

### Requirement 19: Analytics and Usage Tracking

**User Story:** As a system administrator, I want to track system usage and user behavior, so that I can measure impact and improve service delivery.

#### Acceptance Criteria

1. THE NyayMitra_System SHALL track the count of unique users interacting with the system daily, weekly, and monthly
2. THE NyayMitra_System SHALL record the distribution of query types across the five core features
3. THE NyayMitra_System SHALL measure query resolution rate (queries resolved without escalation)
4. THE NyayMitra_System SHALL calculate user retention metrics (returning users within 7 days and 30 days)
5. WHEN collecting analytics data, THE NyayMitra_System SHALL anonymize all personally identifiable information
6. THE Admin_Dashboard SHALL provide analytics report export functionality in CSV format

### Requirement 20: WhatsApp Business API Integration

**User Story:** As a system component, I want to comply with WhatsApp Business API requirements, so that messages are delivered reliably and the account remains in good standing.

#### Acceptance Criteria

1. THE Message_Handler SHALL ensure all text messages comply with WhatsApp's 4096 character limit per message
2. WHEN sending media files, THE Message_Handler SHALL ensure image files do not exceed 16MB
3. THE Message_Handler SHALL format responses using WhatsApp markdown (bold with asterisks, italic with underscores)
4. THE Message_Handler SHALL implement rate limiting to stay within 80 messages per second limit
5. WHEN Twilio webhook retries a message delivery, THE Message_Handler SHALL detect duplicate messages and process only once
6. THE Message_Handler SHALL track message delivery status (sent, delivered, read, failed) via Twilio status callbacks

### Requirement 21: Fallback to Human Assistance

**User Story:** As a user with complex legal needs, I want to be connected to human legal aid when the system cannot help me, so that I receive appropriate assistance for my situation.

#### Acceptance Criteria

1. WHEN a query requires legal advice beyond information provision, THE Intent_Classifier SHALL detect this and recommend human legal assistance
2. WHEN a user mentions a court date within 48 hours, THE NyayMitra_System SHALL flag this as urgent and provide immediate DLSA contact information
3. WHEN a user expresses frustration or dissatisfaction in 3 consecutive messages, THE NyayMitra_System SHALL offer to connect them with DLSA
4. WHEN the Intent_Classifier fails to understand a query after 2 clarification attempts, THE NyayMitra_System SHALL offer DLSA contact as alternative
5. WHEN providing DLSA referral, THE NyayMitra_System SHALL include office address, phone number, and operating hours
6. WHEN a user is referred to DLSA, THE Session_Manager SHALL send a follow-up message after 7 days asking if they received assistance

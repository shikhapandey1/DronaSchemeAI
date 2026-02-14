# Design Document: DronaSchemeAI

## Overview

DronaSchemeAI is an AI-powered citizen assistant system that democratizes access to government welfare schemes across India. The system combines natural language processing, retrieval-augmented generation (RAG), and personalized recommendation algorithms to help citizens discover, understand, and apply for government schemes in their preferred language.

The architecture follows a modular design with clear separation between the presentation layer (chat interface), business logic layer (AI engine and recommendation engine), and data layer (scheme database and vector store). This separation enables independent scaling, testing, and maintenance of each component.

Key design principles:
- **Accuracy over speed**: Use RAG to ensure all scheme information comes from verified sources
- **Simplicity first**: Present complex eligibility rules in plain language
- **Multilingual by default**: Support Hindi, English, and Gujarati throughout the stack
- **Mobile-first**: Optimize for mobile devices where most citizens will access the system
- **Privacy-conscious**: Minimize data collection and encrypt all personal information

## Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        Citizen Layer                         │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │ Web Browser  │  │ Mobile App   │  │ Voice Input  │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                    Presentation Layer                        │
│  ┌──────────────────────────────────────────────────────┐   │
│  │          Chat Interface (Next.js + React)            │   │
│  │  - Message rendering                                 │   │
│  │  - Input handling (text/voice)                       │   │
│  │  - Language selection                                │   │
│  │  - Session management                                │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                     Business Logic Layer                     │
│  ┌──────────────────────────────────────────────────────┐   │
│  │              API Gateway (Next.js API)               │   │
│  └──────────────────────────────────────────────────────┘   │
│                            │                                 │
│         ┌──────────────────┼──────────────────┐             │
│         ▼                  ▼                  ▼             │
│  ┌─────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │   Intent    │  │     RAG      │  │Recommendation│      │
│  │  Detection  │  │    Engine    │  │    Engine    │      │
│  │   Module    │  │              │  │              │      │
│  └─────────────┘  └──────────────┘  └──────────────┘      │
│         │                  │                  │             │
│         └──────────────────┼──────────────────┘             │
│                            ▼                                 │
│  ┌──────────────────────────────────────────────────────┐   │
│  │         AI Engine (Gemini/OpenAI API)                │   │
│  │  - Language detection                                │   │
│  │  - Response generation                               │   │
│  │  - Context management                                │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                        Data Layer                            │
│  ┌──────────────────┐  ┌──────────────────┐                │
│  │  Scheme Database │  │   Vector Store   │                │
│  │  (Supabase/      │  │   (ChromaDB/     │                │
│  │   Firebase)      │  │    Pinecone)     │                │
│  │                  │  │                  │                │
│  │ - Scheme details │  │ - Embeddings     │                │
│  │ - Eligibility    │  │ - Semantic       │                │
│  │ - Documents      │  │   search         │                │
│  │ - Deadlines      │  │                  │                │
│  └──────────────────┘  └──────────────────┘                │
└─────────────────────────────────────────────────────────────┘
```

### Component Interaction Flow

1. **User Query Flow**:
   - Citizen submits query via Chat Interface
   - API Gateway receives request with session context
   - Intent Detection Module classifies query type
   - Based on intent, appropriate engine is invoked

2. **Scheme Search Flow**:
   - RAG Engine generates embedding for query
   - Vector Store returns semantically similar schemes
   - Scheme Database provides full scheme details
   - AI Engine formats response in user's language

3. **Recommendation Flow**:
   - Recommendation Engine receives citizen profile
   - Queries Scheme Database with eligibility filters
   - Ranks matching schemes by relevance and deadline
   - Returns personalized scheme list

4. **Response Generation Flow**:
   - AI Engine receives structured data and context
   - Generates natural language response
   - Translates to target language if needed
   - Returns formatted response to Chat Interface

## Components and Interfaces

### 1. Chat Interface Component

**Responsibilities**:
- Render conversation history
- Handle text and voice input
- Manage language selection
- Display scheme information cards
- Handle session state

**Key Interfaces**:

```typescript
interface Message {
  id: string;
  role: 'user' | 'assistant';
  content: string;
  language: 'hi' | 'en' | 'gu';
  timestamp: Date;
  metadata?: {
    schemes?: SchemeCard[];
    sources?: string[];
  };
}

interface ChatSession {
  sessionId: string;
  userId?: string;
  messages: Message[];
  language: 'hi' | 'en' | 'gu';
  citizenProfile?: CitizenProfile;
  createdAt: Date;
  lastActivity: Date;
}

interface ChatInterfaceProps {
  onSendMessage: (content: string, language: string) => Promise<Message>;
  onVoiceInput: (audioBlob: Blob) => Promise<string>;
  onLanguageChange: (language: 'hi' | 'en' | 'gu') => void;
  session: ChatSession;
}
```

**Implementation Notes**:
- Use React hooks for state management
- Implement optimistic UI updates for better perceived performance
- Store session in localStorage for persistence across page reloads
- Use Web Speech API for voice input
- Implement auto-scroll to latest message

### 2. Intent Detection Module

**Responsibilities**:
- Classify user query into intent categories
- Extract entities (scheme names, locations, etc.)
- Determine confidence level
- Request clarification when needed

**Intent Categories**:
- `scheme_search`: User wants to discover schemes
- `eligibility_check`: User wants to check if they qualify
- `application_guidance`: User needs help applying
- `general_question`: User has a general query
- `profile_update`: User wants to update their information

**Key Interfaces**:

```typescript
interface IntentDetectionRequest {
  query: string;
  language: 'hi' | 'en' | 'gu';
  conversationContext: Message[];
  citizenProfile?: CitizenProfile;
}

interface IntentDetectionResponse {
  intent: IntentCategory;
  confidence: number; // 0.0 to 1.0
  entities: {
    schemeNames?: string[];
    location?: string;
    age?: number;
    income?: number;
  };
  needsClarification: boolean;
  clarificationQuestion?: string;
}

type IntentCategory = 
  | 'scheme_search'
  | 'eligibility_check'
  | 'application_guidance'
  | 'general_question'
  | 'profile_update';
```

**Implementation Notes**:
- Use LLM with structured output for intent classification
- Maintain conversation context for better intent detection
- Set confidence threshold at 0.7 for automatic processing
- Below threshold, ask clarifying questions

### 3. RAG Engine

**Responsibilities**:
- Generate embeddings for queries
- Retrieve relevant scheme documents from vector store
- Rank results by relevance
- Provide source attribution

**Key Interfaces**:

```typescript
interface RAGRequest {
  query: string;
  language: 'hi' | 'en' | 'gu';
  filters?: {
    schemeType?: string[];
    state?: string;
    department?: string;
  };
  topK?: number; // Default: 5
}

interface RAGResponse {
  results: SchemeDocument[];
  sources: SourceReference[];
}

interface SchemeDocument {
  schemeId: string;
  schemeName: string;
  content: string;
  relevanceScore: number;
  metadata: {
    lastUpdated: Date;
    officialUrl: string;
    department: string;
  };
}

interface SourceReference {
  title: string;
  url: string;
  lastVerified: Date;
}
```

**Implementation Notes**:
- Use sentence-transformers for multilingual embeddings
- Store embeddings in ChromaDB or Pinecone
- Implement hybrid search (semantic + keyword) for better recall
- Cache frequently accessed schemes
- Re-rank results using cross-encoder for better precision

### 4. Recommendation Engine

**Responsibilities**:
- Match schemes to citizen profiles
- Evaluate eligibility criteria
- Rank schemes by relevance and urgency
- Filter out expired schemes

**Key Interfaces**:

```typescript
interface CitizenProfile {
  age?: number;
  gender?: 'male' | 'female' | 'other';
  income?: number; // Annual income in INR
  occupation?: string;
  state: string;
  district?: string;
  category?: 'general' | 'obc' | 'sc' | 'st' | 'ews';
  disability?: boolean;
  education?: string;
}

interface RecommendationRequest {
  profile: CitizenProfile;
  limit?: number; // Default: 10
  includePartialMatches?: boolean; // Default: false
}

interface RecommendationResponse {
  schemes: RecommendedScheme[];
  totalMatches: number;
}

interface RecommendedScheme {
  schemeId: string;
  schemeName: string;
  description: string;
  matchScore: number; // 0.0 to 1.0
  eligibilityStatus: 'eligible' | 'partially_eligible' | 'not_eligible';
  missingCriteria?: string[];
  benefits: string[];
  deadline?: Date;
  daysUntilDeadline?: number;
  applicationUrl: string;
}
```

**Eligibility Evaluation Algorithm**:

```
For each scheme:
  1. Load eligibility rules from database
  2. Evaluate each rule against citizen profile:
     - Age range check
     - Income threshold check
     - Gender match
     - Location match (state/district)
     - Category match
     - Occupation match
  3. Calculate match score:
     - Mandatory criteria: must all pass
     - Optional criteria: contribute to score
     - Weighted by importance
  4. Rank by:
     - Primary: match score
     - Secondary: days until deadline (ascending)
     - Tertiary: benefit amount (descending)
```

**Implementation Notes**:
- Store eligibility rules as structured JSON in database
- Use rule engine pattern for flexible criteria evaluation
- Cache profile-based recommendations for 1 hour
- Implement partial matching for discovery (with clear indication)

### 5. Scheme Database

**Responsibilities**:
- Store verified scheme information
- Provide CRUD operations
- Maintain version history
- Support complex queries

**Database Schema**:

```typescript
interface Scheme {
  id: string;
  name: {
    en: string;
    hi: string;
    gu: string;
  };
  description: {
    en: string;
    hi: string;
    gu: string;
  };
  department: string;
  schemeType: 'central' | 'state' | 'district';
  state?: string;
  district?: string;
  eligibilityCriteria: EligibilityRule[];
  benefits: string[];
  requiredDocuments: Document[];
  applicationProcess: ApplicationStep[];
  applicationUrl: string;
  deadline?: Date;
  isActive: boolean;
  createdAt: Date;
  updatedAt: Date;
  verifiedAt: Date;
  officialSourceUrl: string;
}

interface EligibilityRule {
  field: string; // 'age', 'income', 'gender', etc.
  operator: 'eq' | 'gt' | 'lt' | 'gte' | 'lte' | 'in' | 'between';
  value: any;
  isMandatory: boolean;
  weight: number; // For scoring optional criteria
}

interface Document {
  name: {
    en: string;
    hi: string;
    gu: string;
  };
  description: {
    en: string;
    hi: string;
    gu: string;
  };
  isMandatory: boolean;
  examples?: string[];
}

interface ApplicationStep {
  stepNumber: number;
  instruction: {
    en: string;
    hi: string;
    gu: string;
  };
  type: 'online' | 'offline' | 'both';
  estimatedTime?: string;
}
```

**Key Operations**:

```typescript
interface SchemeDatabase {
  // Read operations
  getSchemeById(id: string): Promise<Scheme>;
  searchSchemes(query: string, filters?: SchemeFilters): Promise<Scheme[]>;
  getSchemesByEligibility(profile: CitizenProfile): Promise<Scheme[]>;
  
  // Write operations (admin only)
  createScheme(scheme: Scheme): Promise<string>;
  updateScheme(id: string, updates: Partial<Scheme>): Promise<void>;
  deactivateScheme(id: string): Promise<void>;
  
  // Maintenance operations
  getExpiredSchemes(): Promise<Scheme[]>;
  getSchemeHistory(id: string): Promise<SchemeVersion[]>;
}
```

**Implementation Notes**:
- Use Supabase PostgreSQL for relational data
- Implement row-level security for data protection
- Create indexes on frequently queried fields (state, schemeType, isActive)
- Store multilingual content in JSONB columns
- Implement soft deletes for audit trail

### 6. AI Engine

**Responsibilities**:
- Detect language from user input
- Generate contextual responses
- Translate between supported languages
- Maintain conversation coherence

**Key Interfaces**:

```typescript
interface AIEngineRequest {
  query: string;
  language: 'hi' | 'en' | 'gu';
  intent: IntentCategory;
  context: {
    conversationHistory: Message[];
    retrievedSchemes?: Scheme[];
    citizenProfile?: CitizenProfile;
  };
}

interface AIEngineResponse {
  response: string;
  language: 'hi' | 'en' | 'gu';
  schemeCards?: SchemeCard[];
  followUpSuggestions?: string[];
  sources?: SourceReference[];
}

interface SchemeCard {
  schemeId: string;
  title: string;
  summary: string;
  eligibilityHighlight: string;
  ctaText: string;
  ctaUrl: string;
}
```

**Prompt Engineering Strategy**:

```
System Prompt Template:
You are DronaSchemeAI, a helpful assistant for Indian government schemes.

Guidelines:
- Respond in {language} (Hindi/English/Gujarati)
- Use simple language (8th grade reading level)
- Be accurate - only use provided scheme information
- If unsure, say so clearly
- Format numbers in Indian system (lakhs, crores)
- Be empathetic and encouraging

Context:
- User intent: {intent}
- User profile: {profile}
- Retrieved schemes: {schemes}

User query: {query}

Provide a helpful response that:
1. Directly answers the question
2. Explains eligibility in simple terms
3. Lists required documents if applicable
4. Provides next steps
5. Includes official links
```

**Implementation Notes**:
- Use Gemini Pro or GPT-4 for response generation
- Implement streaming for better UX
- Set temperature to 0.3 for consistent, factual responses
- Use function calling for structured outputs
- Implement fallback to simpler model if primary fails

### 7. Voice Input Handler

**Responsibilities**:
- Convert speech to text
- Handle multiple languages
- Filter background noise
- Provide confidence scores

**Key Interfaces**:

```typescript
interface VoiceInputRequest {
  audioBlob: Blob;
  expectedLanguage?: 'hi' | 'en' | 'gu';
}

interface VoiceInputResponse {
  transcription: string;
  detectedLanguage: 'hi' | 'en' | 'gu';
  confidence: number;
  needsConfirmation: boolean;
}
```

**Implementation Notes**:
- Use Web Speech API for client-side processing when available
- Fallback to Google Speech-to-Text API for better accuracy
- Support Devanagari script for Hindi
- Implement noise cancellation preprocessing
- Show transcription to user for confirmation

## Data Models

### Core Data Models

**User Session Model**:
```typescript
interface UserSession {
  sessionId: string;
  userId?: string; // Optional - anonymous users supported
  startTime: Date;
  lastActivity: Date;
  language: 'hi' | 'en' | 'gu';
  deviceType: 'mobile' | 'desktop' | 'tablet';
  conversationState: {
    currentIntent?: IntentCategory;
    pendingClarification?: string;
    lastSchemeViewed?: string;
  };
  citizenProfile?: CitizenProfile;
}
```

**Conversation Context Model**:
```typescript
interface ConversationContext {
  sessionId: string;
  messages: Message[];
  extractedEntities: {
    schemes: string[];
    locations: string[];
    dates: Date[];
  };
  userPreferences: {
    verbosity: 'concise' | 'detailed';
    includeExamples: boolean;
  };
}
```

**Analytics Event Model**:
```typescript
interface AnalyticsEvent {
  eventId: string;
  sessionId: string;
  eventType: 'query' | 'scheme_view' | 'application_click' | 'error';
  timestamp: Date;
  metadata: {
    query?: string;
    intent?: IntentCategory;
    schemeId?: string;
    errorType?: string;
  };
  language: 'hi' | 'en' | 'gu';
}
```

### Data Flow Patterns

**Query Processing Pipeline**:
```
User Input → Language Detection → Intent Classification → 
  ↓
  ├─ scheme_search → RAG Engine → Scheme Retrieval → Response Generation
  ├─ eligibility_check → Profile Extraction → Recommendation Engine → Eligibility Explanation
  ├─ application_guidance → Scheme Lookup → Document Checklist → Step-by-Step Guide
  └─ general_question → Context Retrieval → AI Response
```

**Recommendation Pipeline**:
```
Citizen Profile → Eligibility Filtering → Scoring → Ranking → 
  ↓
  Format Results → Translate → Return Recommendations
```

**Data Synchronization**:
- Scheme data updated daily from official sources
- Vector embeddings regenerated on scheme updates
- User sessions persisted to database every 5 minutes
- Analytics events batched and sent every 30 seconds

## Error Handling

### Error Categories

1. **User Input Errors**:
   - Empty query
   - Unsupported language
   - Unclear intent
   - Invalid voice input

2. **System Errors**:
   - AI API failures
   - Database connection issues
   - Vector store unavailable
   - Rate limit exceeded

3. **Data Errors**:
   - Scheme not found
   - Missing eligibility criteria
   - Expired scheme accessed
   - Corrupted data

### Error Handling Strategy

**Graceful Degradation**:
```typescript
interface ErrorHandler {
  handleError(error: Error, context: ErrorContext): ErrorResponse;
}

interface ErrorContext {
  component: string;
  operation: string;
  userQuery?: string;
  sessionId: string;
}

interface ErrorResponse {
  userMessage: string; // Friendly message in user's language
  suggestedAction: string;
  canRetry: boolean;
  fallbackResponse?: string;
  logDetails: ErrorLog;
}
```

**Error Recovery Patterns**:

1. **AI API Failure**:
   - Retry with exponential backoff (3 attempts)
   - Fall back to template-based responses
   - Show cached results if available
   - Inform user of degraded service

2. **Database Unavailable**:
   - Serve from cache if query seen recently
   - Show popular schemes as fallback
   - Queue write operations for later
   - Display maintenance message

3. **RAG Engine Failure**:
   - Fall back to keyword search
   - Use pre-indexed popular schemes
   - Reduce topK to lighten load
   - Suggest user try again later

4. **Voice Input Failure**:
   - Offer text input alternative
   - Suggest checking microphone permissions
   - Provide troubleshooting tips
   - Log failure for analysis

**Error Messages by Language**:

```typescript
const errorMessages = {
  ai_api_failure: {
    en: "I'm having trouble processing your request right now. Please try again in a moment.",
    hi: "मुझे अभी आपके अनुरोध को संसाधित करने में परेशानी हो रही है। कृपया कुछ देर बाद पुनः प्रयास करें।",
    gu: "મને અત્યારે તમારી વિનંતી પર પ્રક્રિયા કરવામાં મુશ્કેલી આવી રહી છે. કૃપા કરીને થોડી વાર પછી ફરી પ્રયાસ કરો."
  },
  scheme_not_found: {
    en: "I couldn't find information about that scheme. Could you provide more details or try a different search?",
    hi: "मुझे उस योजना के बारे में जानकारी नहीं मिली। क्या आप अधिक विवरण दे सकते हैं या कोई अन्य खोज आज़मा सकते हैं?",
    gu: "મને તે યોજના વિશે માહિતી મળી નથી. શું તમે વધુ વિગતો આપી શકો છો અથવા કોઈ અલગ શોધ અજમાવી શકો છો?"
  }
};
```

### Logging and Monitoring

**Log Levels**:
- ERROR: System failures requiring immediate attention
- WARN: Degraded performance or recoverable errors
- INFO: Normal operations and user actions
- DEBUG: Detailed diagnostic information

**Key Metrics to Monitor**:
- Response time (p50, p95, p99)
- Error rate by component
- AI API success rate
- Database query performance
- User session duration
- Intent classification accuracy
- Scheme recommendation relevance (user feedback)

**Alerting Thresholds**:
- Error rate > 5% for 5 minutes
- Response time p95 > 5 seconds
- AI API failure rate > 10%
- Database connection failures > 3 in 1 minute

## Testing Strategy

The testing strategy for DronaSchemeAI employs a dual approach combining unit tests for specific scenarios and property-based tests for universal correctness properties. This ensures both concrete bug detection and general correctness verification across the system.

### Testing Framework Selection

**Unit Testing**:
- Framework: Jest (for TypeScript/JavaScript components)
- Assertion Library: Jest built-in matchers
- Mocking: Jest mocks for external dependencies

**Property-Based Testing**:
- Framework: fast-check (JavaScript/TypeScript property-based testing library)
- Configuration: Minimum 100 iterations per property test
- Each property test must reference its corresponding design document property

### Test Organization

```
tests/
├── unit/
│   ├── intent-detection.test.ts
│   ├── rag-engine.test.ts
│   ├── recommendation-engine.test.ts
│   ├── eligibility-evaluator.test.ts
│   └── response-formatter.test.ts
├── property/
│   ├── multilingual.property.test.ts
│   ├── eligibility.property.test.ts
│   ├── recommendation.property.test.ts
│   └── data-integrity.property.test.ts
├── integration/
│   ├── end-to-end-flow.test.ts
│   └── api-gateway.test.ts
└── fixtures/
    ├── sample-schemes.json
    ├── sample-profiles.json
    └── sample-conversations.json
```

### Unit Testing Strategy

**Focus Areas**:
1. **Specific Examples**: Test concrete scenarios with known inputs and outputs
2. **Edge Cases**: Empty inputs, boundary values, special characters
3. **Error Conditions**: Invalid data, missing fields, API failures
4. **Integration Points**: Component interactions, API contracts

**Example Unit Tests**:
- Intent detection with specific Hindi queries
- Eligibility evaluation for edge case profiles (age = 18, income = threshold)
- Response formatting with empty scheme lists
- Voice input with background noise samples
- Database queries with missing optional fields

### Property-Based Testing Strategy

**Configuration**:
```typescript
// All property tests must use this configuration
const propertyTestConfig = {
  numRuns: 100, // Minimum iterations
  timeout: 5000, // 5 seconds per test
  verbose: true
};
```

**Tagging Convention**:
```typescript
// Each property test must include this comment format
// Feature: drona-scheme-ai, Property {N}: {property description}
```

### Test Data Management

**Fixtures**:
- Sample schemes covering various types (central, state, district)
- Citizen profiles representing diverse demographics
- Conversation histories for context testing
- Multilingual content samples

**Data Generators** (for property tests):
```typescript
// Generate random citizen profiles
const arbitraryCitizenProfile = fc.record({
  age: fc.integer({ min: 0, max: 120 }),
  gender: fc.constantFrom('male', 'female', 'other'),
  income: fc.integer({ min: 0, max: 10000000 }),
  state: fc.constantFrom('Maharashtra', 'Gujarat', 'Delhi', ...),
  occupation: fc.string({ minLength: 3, maxLength: 50 })
});

// Generate random schemes
const arbitraryScheme = fc.record({
  name: fc.record({
    en: fc.string({ minLength: 10, maxLength: 100 }),
    hi: fc.string({ minLength: 10, maxLength: 100 }),
    gu: fc.string({ minLength: 10, maxLength: 100 })
  }),
  eligibilityCriteria: fc.array(arbitraryEligibilityRule, { minLength: 1, maxLength: 10 }),
  isActive: fc.boolean()
});
```

### Integration Testing

**API Testing**:
- Test all API endpoints with various inputs
- Verify response formats and status codes
- Test authentication and authorization
- Validate rate limiting

**End-to-End Testing**:
- Complete user journeys (query → recommendation → application guidance)
- Multi-turn conversations with context
- Language switching mid-conversation
- Voice input to text output flow

### Performance Testing

**Load Testing**:
- Simulate 1000 concurrent users
- Measure response times under load
- Identify bottlenecks
- Test auto-scaling behavior

**Stress Testing**:
- Push system beyond normal capacity
- Verify graceful degradation
- Test recovery after failures

### Accessibility Testing

**Automated Checks**:
- Run axe-core for WCAG compliance
- Verify keyboard navigation
- Test screen reader compatibility
- Check color contrast ratios

**Manual Testing**:
- Test with actual screen readers
- Verify voice input/output flow
- Test with various assistive technologies

### Security Testing

**Vulnerability Scanning**:
- Run OWASP ZAP for common vulnerabilities
- Check for SQL injection, XSS, CSRF
- Verify encryption in transit and at rest
- Test authentication mechanisms

**Penetration Testing**:
- Attempt unauthorized data access
- Test rate limiting and DDoS protection
- Verify input sanitization
- Check for information disclosure

### Continuous Integration

**CI Pipeline**:
```yaml
# .github/workflows/test.yml
name: Test Suite
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Install dependencies
        run: npm install
      - name: Run unit tests
        run: npm run test:unit
      - name: Run property tests
        run: npm run test:property
      - name: Run integration tests
        run: npm run test:integration
      - name: Check coverage
        run: npm run test:coverage
      - name: Upload coverage
        uses: codecov/codecov-action@v2
```

**Coverage Requirements**:
- Overall code coverage: > 80%
- Critical paths (eligibility, recommendations): > 95%
- Error handling paths: > 90%

### Test Maintenance

**Regular Updates**:
- Update test fixtures when scheme data changes
- Add tests for new features
- Refactor tests when code changes
- Remove obsolete tests

**Test Review**:
- Review test failures in CI
- Analyze flaky tests
- Monitor test execution time
- Optimize slow tests


## Correctness Properties

A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.

The following properties are derived from the acceptance criteria in the requirements document. Each property represents a universal rule that should hold for all valid inputs, and each will be implemented as a property-based test with a minimum of 100 iterations.

### Property 1: Language Detection Accuracy

*For any* query submitted in Hindi, English, or Gujarati, the system should correctly identify the language of the query.

**Validates: Requirements 1.1**

### Property 2: Response Language Consistency

*For any* query in a specific language (Hindi, English, or Gujarati), the system's response should be in the same language as the query.

**Validates: Requirements 1.2**

### Property 3: Language Switch Adaptation

*For any* conversation where the citizen switches from language A to language B, all subsequent responses should be in language B until another switch occurs.

**Validates: Requirements 1.3**

### Property 4: Mixed Language Handling

*For any* query containing mixed languages, the system should detect the primary language and respond in that language.

**Validates: Requirements 1.4**

### Property 5: Context Preservation Across Language Switches

*For any* conversation where language switches occur, the system should maintain references to entities and topics mentioned before the switch.

**Validates: Requirements 1.5**

### Property 6: Verified Source Attribution

*For any* scheme information retrieved by the RAG engine, the response should include a reference to the verified source.

**Validates: Requirements 2.1, 2.2**

### Property 7: No Hallucination on Missing Information

*For any* query about a non-existent or unavailable scheme, the system should explicitly state that information is unavailable rather than generating unverified content.

**Validates: Requirements 2.3**

### Property 8: Scheme Information Completeness

*For any* scheme retrieved, the response should include eligibility rules, required documents, application links, and deadlines (when applicable).

**Validates: Requirements 2.4**

### Property 9: Profile-Based Matching

*For any* citizen profile with age, income, gender, occupation, and location, the recommendation engine should consider all these attributes when matching schemes.

**Validates: Requirements 3.1**

### Property 10: Relevance-Based Ranking

*For any* set of matching schemes, they should be ordered by relevance score in descending order.

**Validates: Requirements 3.2**

### Property 11: Recommendation Refresh on Profile Update

*For any* citizen profile, if the profile is updated, the recommendations should change to reflect the new profile attributes.

**Validates: Requirements 3.3**

### Property 12: Deadline Prioritization

*For any* set of schemes with equal relevance scores, schemes with earlier deadlines should rank higher than those with later deadlines.

**Validates: Requirements 3.4**

### Property 13: Mandatory Eligibility Invariant

*For any* scheme recommended to a citizen, the citizen must meet all mandatory eligibility criteria for that scheme.

**Validates: Requirements 3.5**

### Property 14: Eligibility Explanation Completeness

*For any* scheme, when explaining eligibility, the system should address each eligibility criterion defined for that scheme.

**Validates: Requirements 4.1**

### Property 15: Unmet Criteria Identification

*For any* citizen profile that doesn't meet all eligibility criteria for a scheme, the system should explicitly list which criteria are not met.

**Validates: Requirements 4.2**

### Property 16: Numeric Threshold Comparison

*For any* eligibility criterion with numeric thresholds (age, income), the explanation should include both the threshold value and the citizen's value.

**Validates: Requirements 4.4**

### Property 17: Application Checklist Completeness

*For any* scheme, the application checklist should include all required documents defined in the scheme database.

**Validates: Requirements 5.1**

### Property 18: Sequential Step Ordering

*For any* scheme's application process, the steps should be presented in sequential order (step 1, step 2, step 3, etc.).

**Validates: Requirements 5.2**

### Property 19: Online Application Link Presence

*For any* scheme with online application capability, the response should include the verified application URL.

**Validates: Requirements 5.3**

### Property 20: Offline Application Contact Information

*For any* scheme with offline application requirement, the response should include office address and contact information.

**Validates: Requirements 5.4**

### Property 21: Deadline Display Completeness

*For any* scheme with an application deadline, the response should include both the deadline date and the calculated days remaining.

**Validates: Requirements 5.5**

### Property 22: Conversation Context Maintenance

*For any* ongoing conversation, when a follow-up question is asked, the system should have access to information from previous messages in the session.

**Validates: Requirements 6.2**

### Property 23: Contextual Interpretation

*For any* follow-up question containing pronouns or references (e.g., "it", "that scheme"), the system should resolve them to entities mentioned in previous messages.

**Validates: Requirements 6.3**

### Property 24: Clarification on Low Confidence

*For any* query where intent detection confidence is below the threshold (0.7), the system should ask a clarifying question rather than providing a potentially incorrect response.

**Validates: Requirements 6.4**

### Property 25: Multilingual Voice Transcription

*For any* voice input in Hindi, English, or Gujarati, the system should convert it to text in the correct language.

**Validates: Requirements 7.1**

### Property 26: Transcription Display

*For any* voice input, the system should display the transcribed text to the citizen for confirmation.

**Validates: Requirements 7.2**

### Property 27: Low Confidence Voice Handling

*For any* voice transcription with confidence below the threshold, the system should ask the citizen to repeat or rephrase.

**Validates: Requirements 7.3**

### Property 28: Voice-Text Equivalence

*For any* query, whether submitted via voice (after transcription) or text, the system should produce equivalent results.

**Validates: Requirements 7.5**

### Property 29: Data Deletion Completeness

*For any* citizen who requests data deletion, all personal information should be removed and no longer retrievable after the deletion process completes.

**Validates: Requirements 9.3**

### Property 30: Session Memory Cleanup

*For any* citizen session that ends, sensitive information should not be accessible in memory after the session cleanup process.

**Validates: Requirements 9.5**

### Property 31: Error Logging and User Messaging

*For any* component failure or error, the system should both log the error details and display a user-friendly message to the citizen.

**Validates: Requirements 10.3**

### Property 32: RAG Engine Failure Handling

*For any* situation where the RAG engine is unavailable, the system should inform the citizen and suggest when to retry.

**Validates: Requirements 10.4**

### Property 33: Scheme Schema Validation

*For any* new scheme added to the database, it should pass schema validation before being stored.

**Validates: Requirements 11.1**

### Property 34: Version History Maintenance

*For any* scheme that is updated, the previous version should remain accessible in the version history.

**Validates: Requirements 11.2**

### Property 35: Inactive Scheme Exclusion

*For any* scheme marked as inactive or expired, it should not appear in recommendation results.

**Validates: Requirements 11.3**

### Property 36: Conflict Flagging

*For any* scheme update that conflicts with existing data, the conflict should be flagged for administrator review rather than silently overwriting.

**Validates: Requirements 11.5**

### Property 37: Intent Classification Completeness

*For any* citizen query, the AI engine should assign exactly one intent category from the defined set (scheme_search, eligibility_check, application_guidance, general_question, profile_update).

**Validates: Requirements 12.1**

### Property 38: Intent-Based Routing

*For any* query classified as scheme_search intent, the recommendation engine should be invoked.

**Validates: Requirements 12.2**

### Property 39: Eligibility Check Routing

*For any* query classified as eligibility_check intent, the system should retrieve the specific scheme and evaluate eligibility against the citizen profile.

**Validates: Requirements 12.3**

### Property 40: Low Confidence Intent Handling

*For any* query where intent classification confidence is below the threshold, the system should ask clarifying questions.

**Validates: Requirements 12.4**

### Property 41: Reading Level Compliance

*For any* response generated, the text should have a readability score appropriate for 8th-grade reading level or below.

**Validates: Requirements 13.1**

### Property 42: Complex Information Formatting

*For any* response explaining multiple steps or rules, the information should be formatted as numbered lists or bullet points.

**Validates: Requirements 13.2**

### Property 43: Indian Number Formatting

*For any* numeric value of 100,000 or greater, the system should format it using the Indian numbering system (lakhs, crores).

**Validates: Requirements 13.3**

### Property 44: Long Response Summary Offer

*For any* response exceeding 200 words, the system should offer to provide a summary first.

**Validates: Requirements 13.4**

### Property 45: Error Message Presence

*For any* error encountered, the system should display a message explaining what went wrong in simple terms.

**Validates: Requirements 14.1**

### Property 46: Query Processing Failure Suggestions

*For any* query that cannot be processed, the system should suggest alternative ways to phrase the question.

**Validates: Requirements 14.2**

### Property 47: External Service Failure Communication

*For any* external service unavailability, the system should inform the citizen and provide an estimated recovery time.

**Validates: Requirements 14.3**

### Property 48: Voice Input Fallback

*For any* voice input failure, the system should offer text input as an alternative.

**Validates: Requirements 14.4**

### Property 49: Scheme Retrieval Error Handling

*For any* error during scheme retrieval, the system should log error details for debugging and display a user-friendly message to the citizen.

**Validates: Requirements 14.5**

### Property 50: Audio Text Alternative

*For any* audio output provided by the system, a text alternative should also be available.

**Validates: Requirements 15.4**

### Property Reflection Summary

After analyzing all acceptance criteria, several properties were combined to eliminate redundancy:

- Properties 6 combines requirements 2.1 and 2.2 (both about verified sources and attribution)
- Properties for intent-based routing (38, 39) are kept separate as they test different routing paths
- Language-related properties (1-5) are kept separate as they test distinct aspects of multilingual support
- Error handling properties (31, 45, 49) are kept separate as they test different error scenarios

The properties focus on testable, universal rules while excluding:
- Subjective criteria (UI aesthetics, "simple language" without metrics)
- Performance requirements (better suited for load testing)
- Operational requirements (uptime SLAs, data sync timing)
- Manual testing requirements (screen reader compatibility, responsive design)

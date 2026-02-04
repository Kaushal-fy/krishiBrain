# Design Document: Krishi Brain AI Agriculture Platform

## System Overview

Krishi Brain is a production-ready, mobile-first, voice-first AI agriculture platform designed for pan-India deployment. The system provides intelligent crop recommendations through a layered architecture combining deterministic decision engines with AWS Bedrock AI reasoning, delivered via voice interfaces in local languages.

## Architecture Principles

- **Voice-First Design**: Primary interaction through speech with visual backup
- **AI Explainability**: Transparent reasoning with auditable decision processes  
- **Role-Based Access**: Secure, role-specific data visibility and functionality
- **API Abstraction**: Plug-and-play interfaces for external data sources
- **Mobile Optimization**: Designed for smartphone access in rural connectivity conditions
- **Scalable Infrastructure**: Cloud-native architecture supporting pan-India scale

## System Architecture

### High-Level Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                        KRISHI BRAIN PLATFORM                    │
├─────────────────────────────────────────────────────────────────┤
│                     PRESENTATION LAYER                          │
├─────────────────┬─────────────────┬─────────────────┬───────────┤
│   Farmer App    │  Buyer Portal   │ Storage Portal  │Admin Panel│
│  (Voice-First)  │  (Web Dashboard)│ (Web Dashboard) │(Dashboard)│
├─────────────────┴─────────────────┴─────────────────┴───────────┤
│                      VOICE LAYER                                │
├─────────────────┬─────────────────┬─────────────────────────────┤
│Amazon Transcribe│  AWS Bedrock    │      Amazon Polly           │
│ (Speech-to-Text)│(AI Reasoning)   │    (Text-to-Speech)         │
├─────────────────┴─────────────────┴─────────────────────────────┤
│                    BUSINESS LOGIC LAYER                         │
├─────────────────┬─────────────────┬─────────────────────────────┤
│Decision Engine  │ Recommendation  │    Lifecycle Tracking       │
│(Rules+Stats)    │    Service      │       Service               │
├─────────────────┴─────────────────┴─────────────────────────────┤
│                     DATA ACCESS LAYER                           │
├─────────────────┬─────────────────┬─────────────────────────────┤
│  User Service   │  Price Provider │    Weather Service          │
│                 │   Interface     │                             │
├─────────────────┴─────────────────┴─────────────────────────────┤
│                    EXTERNAL APIS                                │
├─────────────────┬─────────────────┬─────────────────────────────┤
│Weather APIs     │  Price APIs     │  Government Data            │
│Visual Crossing  │ ManufacMagnet   │  ICAR Crop Calendars        │
│Tomorrow.io      │ AgriBazaar      │  Agro-climatic Zones        │
│Meteostat        │ NCDEX           │                             │
└─────────────────┴─────────────────┴─────────────────────────────┘
```

## Detailed Component Design

### 1. Authentication & Authorization System

**Components:**
- Phone/OTP verification service
- Role-based access control (RBAC)
- Session management
- JWT token handling

**Implementation:**
```typescript
interface AuthService {
  sendOTP(phoneNumber: string): Promise<boolean>
  verifyOTP(phoneNumber: string, otp: string): Promise<AuthToken>
  selectRole(token: AuthToken, role: UserRole): Promise<UserSession>
  validateSession(token: string): Promise<UserSession>
}

enum UserRole {
  FARMER = 'farmer',
  BUYER_TRADER = 'buyer_trader', 
  STORAGE_PROVIDER = 'storage_provider',
  ADMIN = 'admin'
}
```

**Data Visibility Rules:**
- Farmers: Own data + recommendations + regional storage/buyer listings
- Buyers: Aggregated regional supply + crop forecasts (no individual farmer data)
- Storage Providers: Own bookings + farmer interaction data
- Admins: Full system access + audit trails

### 2. Voice Processing Layer

**Architecture:**
```
Voice Input → Amazon Transcribe → Intent Recognition → Business Logic
                                                            ↓
Voice Output ← Amazon Polly ← Response Generation ← AWS Bedrock
```

**Components:**

**Speech-to-Text Service:**
```typescript
interface SpeechService {
  transcribe(audioBuffer: Buffer, language: string): Promise<string>
  detectIntent(text: string): Promise<Intent>
  supportedLanguages: string[] // Hindi, Telugu, Tamil, Bengali, etc.
}
```

**Text-to-Speech Service:**
```typescript
interface VoiceService {
  synthesize(text: string, language: string, voice: string): Promise<Buffer>
  getAvailableVoices(language: string): Promise<Voice[]>
}
```

**Intent Recognition:**
- Crop recommendation requests
- Expense logging
- Storage/buyer searches
- Follow-up questions
- Lifecycle updates

### 3. Decision Engine (Deterministic Core)

**Purpose:** Generate structured crop recommendations using rules and statistical models

**Input Data Structure:**
```typescript
interface FarmerInput {
  landSize: number // acres
  budget: number // INR
  irrigationType: 'rainfed' | 'drip' | 'flood' | 'sprinkler'
  soilType: string
  previousCrops: string[]
  sowingDate: Date
  location: GeoLocation
}

interface ExternalData {
  weather: WeatherData
  prices: CropPriceData
  agroClimaticZone: AgroZoneData
}
```

**Output Structure:**
```typescript
interface CropRecommendation {
  recommendedCrop: string
  alternatives: CropAlternative[]
  expectedProfitRange: ProfitRange
  riskFactors: RiskFactor[]
  sowingWindow: DateRange
  harvestWindow: DateRange
  reasoning: StructuredReasoning
}

interface CropAlternative {
  crop: string
  riskLevel: 'low' | 'medium' | 'high'
  profitPotential: number
  reasons: string[]
}
```

**Algorithm Components:**
1. **Crop Viability Filter:** Remove crops unsuitable for agro-climatic zone
2. **Profit Calculator:** Expected returns based on historical prices and costs
3. **Risk Assessor:** Weather and market volatility scoring
4. **Ranking Engine:** Multi-criteria decision analysis
5. **Timing Optimizer:** Optimal sowing/harvest windows

### 4. AI Reasoning & Explainability Layer

**AWS Bedrock Integration:**
```typescript
interface AIReasoningService {
  explainRecommendation(
    recommendation: CropRecommendation,
    language: string
  ): Promise<ExplanationResponse>
  
  answerFollowUp(
    question: string,
    context: CropRecommendation,
    language: string
  ): Promise<string>
}

interface ExplanationResponse {
  summary: string // "Maize is best for your 5-acre land because..."
  detailed: string // Full explanation with reasoning
  voiceFriendly: string // Optimized for speech synthesis
  keyPoints: string[] // Bullet points for visual display
}
```

**Bedrock Model Selection:**
- **Primary:** Claude 3 Sonnet for complex reasoning
- **Fallback:** Amazon Titan Text for cost optimization
- **Specialized:** Fine-tuned models for agricultural terminology

**Prompt Engineering:**
```typescript
const EXPLANATION_PROMPT = `
You are an agricultural advisor explaining crop recommendations to Indian farmers.
Convert this structured recommendation into simple, clear explanations in {language}.

Recommendation Data: {structuredData}
Farmer Context: {farmerProfile}

Provide:
1. Main recommendation with confidence level
2. Why this crop is suitable (2-3 key reasons)
3. Why alternatives were not chosen
4. Risk factors in simple terms
5. Expected timeline and profit range

Use farmer-friendly language, avoid technical jargon.
`;
```

### 5. Price Provider Interface (Plug-and-Play)

**Abstract Interface:**
```typescript
interface PriceProvider {
  getCurrentPrices(crops: string[], region: string): Promise<CropPrice[]>
  getHistoricalPrices(
    crop: string, 
    region: string, 
    period: DateRange
  ): Promise<HistoricalPrice[]>
  getPriceForecasts(crop: string, region: string): Promise<PriceForecast[]>
}

// Implementations
class ManufacMagnetProvider implements PriceProvider { ... }
class AgriBazaarProvider implements PriceProvider { ... }
class NCDEXProvider implements PriceProvider { ... }
```

**Price Data Structure:**
```typescript
interface CropPrice {
  crop: string
  region: string
  price: number // INR per quintal
  market: string // mandi name
  date: Date
  quality: 'FAQ' | 'Grade-A' | 'Grade-B'
  trend: 'rising' | 'falling' | 'stable'
}
```

**Failover Strategy:**
1. Primary API (configured per deployment)
2. Secondary API fallback
3. Cached historical data
4. Manual price updates (admin override)

### 6. Weather Service Integration

**Multi-Provider Support:**
```typescript
interface WeatherProvider {
  getCurrentWeather(location: GeoLocation): Promise<WeatherData>
  getForecast(location: GeoLocation, days: number): Promise<WeatherForecast[]>
  getHistoricalWeather(
    location: GeoLocation, 
    period: DateRange
  ): Promise<HistoricalWeather[]>
}

// Provider implementations
class VisualCrossingProvider implements WeatherProvider { ... }
class TomorrowIOProvider implements WeatherProvider { ... }
class MeteostatProvider implements WeatherProvider { ... }
```

**Weather Data for Decision Making:**
```typescript
interface WeatherData {
  temperature: TemperatureRange
  rainfall: number // mm
  humidity: number // percentage
  windSpeed: number // km/h
  soilMoisture?: number // if available
  uvIndex: number
  date: Date
}

interface WeatherRisk {
  droughtRisk: 'low' | 'medium' | 'high'
  floodRisk: 'low' | 'medium' | 'high'
  heatStress: boolean
  unseasonalRain: boolean
  cycloneRisk?: 'low' | 'medium' | 'high' // coastal areas
}
```

### 7. User Interface Design

#### Farmer Mobile App (Voice-First)

**Screen Hierarchy:**
```
Home Screen (Voice Activated)
├── Crop Recommendations
│   ├── Current Recommendations
│   ├── Alternative Crops
│   └── Risk Analysis
├── My Farm
│   ├── Current Crops
│   ├── Expenses
│   └── Harvest Planning
├── Find Services
│   ├── Storage Providers
│   └── Buyers
└── Profile & Settings
```

**Voice Interface Flow:**
1. **Wake Word:** "Hey Krishi" or tap-to-speak
2. **Intent Recognition:** Classify farmer request
3. **Data Collection:** Voice prompts for missing information
4. **Processing:** Show loading with voice feedback
5. **Response:** Audio explanation + visual cards
6. **Follow-up:** "Do you have any questions?"

**Visual Design Elements:**
- **Colors:** Green (#2E7D32), Earth Brown (#5D4037), Sky Blue (#1976D2)
- **Typography:** Large, high-contrast fonts (minimum 16px)
- **Icons:** Agricultural symbols (tractor, crops, weather)
- **Cards:** Crop comparison with profit/risk indicators
- **Buttons:** Large touch targets (minimum 44px)

#### Buyer/Trader Web Portal

**Dashboard Components:**
```typescript
interface BuyerDashboard {
  supplyHeatmap: RegionalSupplyMap
  priceCharts: CropPriceChart[]
  buyingIntents: BuyingIntent[]
  farmerConnections: FarmerContact[]
  marketForecasts: MarketForecast[]
}
```

**Key Features:**
- Regional crop availability heatmaps
- Price trend analysis and forecasting
- Supply-demand matching algorithms
- Farmer contact facilitation (privacy-preserving)
- Procurement planning tools

#### Storage Provider Portal

**Core Functionality:**
```typescript
interface StoragePortal {
  facilityManagement: StorageFacility[]
  bookingCalendar: BookingCalendar
  capacityTracking: CapacityMetrics
  pricingManagement: PricingRules
  farmerInteractions: FarmerBooking[]
}
```

### 8. Data Models

**Core Entities:**

```typescript
// User Management
interface User {
  id: string
  phoneNumber: string
  role: UserRole
  profile: UserProfile
  createdAt: Date
  lastActive: Date
}

interface FarmerProfile extends UserProfile {
  landHoldings: LandHolding[]
  preferredLanguage: string
  experienceLevel: 'beginner' | 'intermediate' | 'expert'
  farmingHistory: CropHistory[]
}

// Crop and Farming Data
interface CropHistory {
  crop: string
  season: string
  year: number
  landSize: number
  expenses: ExpenseRecord[]
  yield: number
  revenue: number
  profit: number
}

interface ExpenseRecord {
  category: 'seeds' | 'fertilizer' | 'pesticide' | 'labor' | 'irrigation' | 'other'
  amount: number
  date: Date
  description?: string
}

// Market Data
interface MarketData {
  crop: string
  region: string
  prices: PriceHistory[]
  demand: DemandIndicator[]
  supply: SupplyIndicator[]
  lastUpdated: Date
}
```

### 9. API Design

**RESTful API Structure:**

```typescript
// Authentication
POST /api/auth/send-otp
POST /api/auth/verify-otp
POST /api/auth/select-role
DELETE /api/auth/logout

// Farmer APIs
GET /api/farmer/recommendations
POST /api/farmer/profile
POST /api/farmer/expenses
GET /api/farmer/history
POST /api/farmer/voice-query

// Voice Processing
POST /api/voice/transcribe
POST /api/voice/synthesize
POST /api/voice/process-query

// Market Data
GET /api/market/prices/{crop}/{region}
GET /api/market/forecasts/{crop}/{region}
GET /api/market/trends

// Storage & Buyers
GET /api/storage/providers
POST /api/storage/booking
GET /api/buyers/intents
POST /api/buyers/contact-farmer
```

**GraphQL Schema for Complex Queries:**
```graphql
type Query {
  cropRecommendations(input: FarmerInput!): [CropRecommendation!]!
  marketAnalysis(crop: String!, region: String!): MarketAnalysis!
  storageOptions(location: GeoLocation!, capacity: Float!): [StorageOption!]!
}

type Mutation {
  logExpense(expense: ExpenseInput!): ExpenseRecord!
  updateCropStatus(cropId: ID!, status: CropStatus!): Crop!
  bookStorage(storageId: ID!, booking: BookingInput!): Booking!
}
```

### 10. Deployment Architecture

**Cloud Infrastructure (AWS):**

```yaml
Production Environment:
  Compute:
    - ECS Fargate for microservices
    - Lambda for voice processing
    - API Gateway for REST endpoints
  
  Storage:
    - RDS PostgreSQL for transactional data
    - DynamoDB for user sessions
    - S3 for voice recordings and static assets
    - ElastiCache Redis for caching
  
  AI/ML:
    - Bedrock for LLM reasoning
    - Transcribe for speech-to-text
    - Polly for text-to-speech
    - SageMaker for custom models (future)
  
  Monitoring:
    - CloudWatch for metrics and logs
    - X-Ray for distributed tracing
    - SNS for alerts
```

**Microservices Architecture:**
```
┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐
│  User Service   │  │ Voice Service   │  │Recommendation   │
│                 │  │                 │  │   Service       │
└─────────────────┘  └─────────────────┘  └─────────────────┘
┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐
│ Market Service  │  │Storage Service  │  │ Analytics       │
│                 │  │                 │  │   Service       │
└─────────────────┘  └─────────────────┘  └─────────────────┘
```

### 11. Security Considerations

**Data Protection:**
- End-to-end encryption for voice data
- PII tokenization for farmer data
- Role-based data access controls
- API rate limiting and DDoS protection
- Regular security audits and penetration testing

**Privacy Compliance:**
- GDPR-compliant data handling
- Indian data localization requirements
- Farmer consent management
- Right to data deletion
- Audit trails for data access

### 12. Performance Requirements

**Response Time Targets:**
- Voice transcription: < 2 seconds
- Crop recommendations: < 5 seconds
- Voice synthesis: < 3 seconds
- Dashboard loading: < 2 seconds
- Mobile app startup: < 3 seconds

**Scalability Targets:**
- Support 1M+ farmers across India
- Handle 10K+ concurrent voice sessions
- Process 100K+ daily recommendations
- 99.9% uptime SLA
- Auto-scaling based on demand

### 13. Testing Strategy

**Property-Based Testing Framework:** Jest with fast-check

**Correctness Properties:**

**Property 1: Recommendation Consistency**
```typescript
// Validates: Requirements 3.6, 3.7
property('crop recommendations are consistent for identical inputs', 
  fc.record({
    landSize: fc.float(0.1, 100),
    budget: fc.integer(10000, 1000000),
    location: fc.geoLocation(),
    // ... other farmer inputs
  }),
  (farmerInput) => {
    const rec1 = decisionEngine.getRecommendations(farmerInput);
    const rec2 = decisionEngine.getRecommendations(farmerInput);
    
    expect(rec1.recommendedCrop).toBe(rec2.recommendedCrop);
    expect(rec1.alternatives).toEqual(rec2.alternatives);
  }
);
```

**Property 2: Risk Score Validity**
```typescript
// Validates: Requirements 3.5, 4.6
property('risk scores are within valid bounds and properly ordered',
  fc.cropRecommendationData(),
  (recommendation) => {
    // Risk scores should be 0-100
    expect(recommendation.riskScore).toBeGreaterThanOrEqual(0);
    expect(recommendation.riskScore).toBeLessThanOrEqual(100);
    
    // Higher risk crops should have higher risk scores than lower risk ones
    const sortedByRisk = recommendation.alternatives.sort((a, b) => 
      riskLevel(a.riskLevel) - riskLevel(b.riskLevel)
    );
    
    for (let i = 1; i < sortedByRisk.length; i++) {
      expect(sortedByRisk[i].riskScore).toBeGreaterThanOrEqual(
        sortedByRisk[i-1].riskScore
      );
    }
  }
);
```

**Property 3: Voice Processing Roundtrip**
```typescript
// Validates: Requirements 2.1, 2.4
property('voice processing maintains semantic meaning',
  fc.farmerQuery(),
  async (originalQuery) => {
    const transcribed = await voiceService.transcribe(
      await voiceService.synthesize(originalQuery, 'hi-IN')
    );
    
    const originalIntent = await intentService.classify(originalQuery);
    const transcribedIntent = await intentService.classify(transcribed);
    
    expect(originalIntent.type).toBe(transcribedIntent.type);
    expect(originalIntent.confidence).toBeGreaterThan(0.8);
  }
);
```

**Property 4: Price Data Consistency**
```typescript
// Validates: Requirements 9.1, 9.2
property('price provider interface maintains data consistency',
  fc.record({
    crop: fc.cropName(),
    region: fc.indianRegion(),
    dateRange: fc.dateRange()
  }),
  async ({ crop, region, dateRange }) => {
    const provider1 = new ManufacMagnetProvider();
    const provider2 = new AgriBazaarProvider();
    
    const prices1 = await provider1.getHistoricalPrices(crop, region, dateRange);
    const prices2 = await provider2.getHistoricalPrices(crop, region, dateRange);
    
    // Prices should be in reasonable range (not negative, not extremely high)
    prices1.forEach(price => {
      expect(price.price).toBeGreaterThan(0);
      expect(price.price).toBeLessThan(100000); // INR per quintal
    });
    
    // Date ranges should match request
    prices1.forEach(price => {
      expect(price.date).toBeGreaterThanOrEqual(dateRange.start);
      expect(price.date).toBeLessThanOrEqual(dateRange.end);
    });
  }
);
```

### 14. Monitoring and Analytics

**Key Metrics:**
- Voice recognition accuracy by language
- Recommendation acceptance rate
- User engagement and retention
- API response times and error rates
- Cost per recommendation
- Farmer profit outcomes (long-term)

**Business Intelligence:**
- Regional crop adoption patterns
- Market price prediction accuracy
- Storage utilization rates
- Buyer-farmer connection success rates
- Platform ROI for farmers

### 15. Risks and Mitigations

**Technical Risks:**
1. **API Dependency:** Multiple price/weather providers with failover
2. **Voice Recognition Accuracy:** Continuous model improvement and fallback to text
3. **Scalability:** Auto-scaling infrastructure and performance monitoring
4. **Data Quality:** Validation pipelines and anomaly detection

**Business Risks:**
1. **Farmer Adoption:** Extensive field testing and local language support
2. **Market Accuracy:** Conservative profit estimates and risk disclosure
3. **Regulatory Compliance:** Legal review and government partnership
4. **Competition:** Unique AI explainability and voice-first differentiation

**Operational Risks:**
1. **Data Privacy:** Encryption, access controls, and audit trails
2. **System Downtime:** Multi-region deployment and disaster recovery
3. **Cost Management:** Usage monitoring and optimization
4. **Support Scaling:** Automated support and regional help centers

This comprehensive design provides a production-ready architecture for the Krishi Brain platform, emphasizing voice-first interaction, AI explainability, and scalable infrastructure to serve farmers across India.
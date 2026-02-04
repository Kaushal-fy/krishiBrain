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

## System Diagrams

### 1. High-Level Architecture Diagram

**Purpose**: Shows technical components, services, and data flow

```
┌─────────────────────────────────────────────────────────────────┐
│                        KRISHI BRAIN PLATFORM                    │
├─────────────────────────────────────────────────────────────────┤
│                     PRESENTATION LAYER                          │
├─────────────────┬───────CE LAYER                                │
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
```

## System Diagrams

### 1. Architecture Diagram (Technical Infrastructure)

**Purpose**: Shows system components, their relationships, and technical infrastructure  
**Audience**: Developers, architects, DevOps teams  
**Focus**: Technical implementation, data flow, services, databases, APIs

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

### 2. Process Flow Diagrams (Business Logic)

**Purpose**: Shows business processes and user journeys step-by-step  
**Audience**: Product managers, business analysts, stakeholders  
**Focus**: User actions, decision points, business logic flow

#### 2.1 Farmer Crop Recommendation Flow

```
[Farmer Opens App] 
        ↓
[Voice: "Hey Krishi, what should I grow?"]
        ↓
[Amazon Transcribe] → [Intent: Get Recommendation]
        ↓
[Collect Missing Data]
├─ Land Size? → [Voice Input] → [Transcribe]
├─ Budget? → [Voice Input] → [Transcribe] 
├─ Irrigation? → [Voice Input] → [Transcribe]
└─ Location → [GPS/Voice Input]
        ↓
[Decision Engine Processing]
├─ Fetch Weather Data → [Visual Crossing API]
├─ Fetch Price Data → [ManufacMagnet API]
├─ Get Agro-climatic Data → [Government DB]
└─ Apply Farmer Profile → [User Database]
        ↓
[Generate Structured Recommendation]
├─ Crop Viability Filter
├─ Profit Calculator  
├─ Risk Assessment
└─ Ranking Algorithm
        ↓
[AWS Bedrock AI Reasoning]
├─ Convert to Natural Language
├─ Translate to Local Language
└─ Optimize for Voice Delivery
        ↓
[Amazon Polly Text-to-Speech]
        ↓
[Deliver Audio + Visual Cards]
        ↓
[Follow-up Questions?]
├─ "Why not sugarcane?" → [Process Question]
├─ "Show me storage options" → [Storage Flow]
└─ "Log my expenses" → [Expense Flow]
```

#### 2.2 Buyer Market Intelligence Flow

```
[Buyer Logs In] → [Role: Buyer/Trader]
        ↓
[Dashboard Loading]
├─ Regional Supply Data
├─ Price Trends
└─ Market Forecasts
        ↓
[Buyer Actions]
├─ [View Supply Heatmap]
│   ├─ Select Region → [Show Crop Availability]
│   ├─ Filter by Crop → [Show Regional Distribution]  
│   └─ View Risk Factors → [Weather/Market Risks]
│
├─ [Publish Buying Intent]
│   ├─ Crop Type → [Dropdown Selection]
│   ├─ Quantity → [Input Field]
│   ├─ Price Range → [Slider Input]
│   ├─ Timeline → [Date Picker]
│   └─ Location → [Map Selection]
│   
└─ [Connect with Farmers]
    ├─ View Aggregated Supply → [No Individual Data]
    ├─ Send Connection Request → [Platform Mediated]
    └─ Negotiate Terms → [In-App Messaging]
```

#### 2.3 Storage Provider Service Flow

```
[Storage Provider Registration]
        ↓
[Facility Details Input]
├─ Storage Type → [Cold/Dry Selection]
├─ Capacity → [Numeric Input]
├─ Location → [GPS/Address]
├─ Pricing → [Rate per Unit]
└─ Availability → [Calendar Setup]
        ↓
[Admin Approval Process]
├─ Document Verification
├─ Facility Inspection
└─ Approval/Rejection
        ↓
[Live on Platform]
        ↓
[Farmer Discovery]
├─ Location-based Search
├─ Capacity Matching
└─ Price Comparison
        ↓
[Booking Process]
├─ Farmer Selects Storage
├─ Booking Request
├─ Provider Confirmation
└─ Payment Processing
        ↓
[Utilization Tracking]
├─ Capacity Monitoring
├─ Revenue Tracking
└─ Performance Analytics
```

### 3. Wireframes and User Interface Mockups

**Purpose**: Shows user interface layout and visual design  
**Audience**: Designers, developers, users for feedback  
**Focus**: Screen layouts, navigation, visual elements, user interactions

#### 3.1 Farmer Mobile App Wireframes

**Home Screen (Voice-First)**
```
┌─────────────────────────────────┐
│ ☰  Krishi Brain        🔊 हिंदी │
├─────────────────────────────────┤
│                                 │
│     🎤 "Hey Krishi..."          │
│    [TAP TO SPEAK]               │
│                                 │
├─────────────────────────────────┤
│ Quick Actions:                  │
│                                 │
│ [🌾 Get Recommendations]        │
│                                 │
│ [💰 Log Expenses]               │
│                                 │
│ [🏪 Find Storage]               │
│                                 │
│ [🚚 Find Buyers]                │
│                                 │
├─────────────────────────────────┤
│ My Current Crops:               │
│ 🌽 Maize - Day 45              │
│ 🌾 Wheat - Harvest Ready       │
└─────────────────────────────────┘
```

**Crop Recommendation Screen**
```
┌─────────────────────────────────┐
│ ← Recommendations      🔊 Play  │
├─────────────────────────────────┤
│ 🌽 MAIZE (Recommended)          │
│ ⭐⭐⭐⭐⭐ Best Choice          │
│                                 │
│ Expected Profit: ₹45,000-55,000 │
│ Risk Level: 🟢 Low              │
│ Sowing: Next 2 weeks            │
│                                 │
│ [🔊 Why Maize?] [📊 Details]    │
├─────────────────────────────────┤
│ Other Options:                  │
│                                 │
│ 🌾 WHEAT                        │
│ ⭐⭐⭐⭐ Good Choice             │
│ Profit: ₹35,000-42,000          │
│ Risk: 🟡 Medium                 │
│                                 │
│ 🌿 SUGARCANE                    │
│ ⭐⭐⭐ Risky                    │
│ Profit: ₹60,000-80,000          │
│ Risk: 🔴 High                   │
│ [🔊 Why Not?]                   │
└─────────────────────────────────┘
```

**Voice Interaction Screen**
```
┌─────────────────────────────────┐
│ 🎤 Listening...                 │
├─────────────────────────────────┤
│                                 │
│     ●●●●●●●●●●                  │
│   Audio Waveform Animation      │
│                                 │
│ "मुझे गेहूं क्यों नहीं उगाना      │
│  चाहिए?"                       │
│                                 │
│ (Why shouldn't I grow wheat?)   │
│                                 │
├─────────────────────────────────┤
│ 🔊 Krishi is thinking...        │
│                                 │
│ [⏹ Stop] [🔄 Repeat Question]   │
└─────────────────────────────────┘
```

#### 3.2 Buyer Web Portal Wireframes

**Buyer Dashboard**
```
┌─────────────────────────────────────────────────────────────────┐
│ Krishi Brain - Buyer Portal                    Profile ▼       │
├─────────────────────────────────────────────────────────────────┤
│ Market Overview                                                 │
│                                                                 │
│ ┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐    │
│ │ Total Supply    │ │ Active Farmers  │ │ Avg Price       │    │
│ │ 2.5M Tonnes     │ │ 15,420         │ │ ₹2,850/quintal  │    │
│ └─────────────────┘ └─────────────────┘ └─────────────────┘    │
│                                                                 │
├─────────────────────────────────────────────────────────────────┤
│ Regional Supply Heatmap                                         │
│                                                                 │
│ ┌─────────────────────────────────────────────────────────────┐ │
│ │        🗺️ India Map with Color-coded Regions               │ │
│ │                                                             │ │
│ │ Punjab: 🟢 High Supply (Wheat, Rice)                       │ │
│ │ Maharashtra: 🟡 Medium Supply (Cotton, Sugarcane)          │ │
│ │ Karnataka: 🟠 Low Supply (Maize, Pulses)                   │ │
│ │                                                             │ │
│ │ Legend: 🟢 High 🟡 Medium 🟠 Low 🔴 Very Low              │ │
│ └─────────────────────────────────────────────────────────────┘ │
│                                                                 │
├─────────────────────────────────────────────────────────────────┤
│ Price Trends                          My Buying Intents        │
│                                                                 │
│ ┌─────────────────────────────────┐   ┌─────────────────────┐   │
│ │ 📈 Wheat Price Chart            │   │ Wheat - 500 tonnes  │   │
│ │                                 │   │ ₹2,800-3,000       │   │
│ │ ₹3000 ┌─┐                       │   │ Status: Active      │   │
│ │       │ │ ┌─┐                   │   │                     │   │
│ │ ₹2800 └─┘ │ │ ┌─┐               │   │ Rice - 1000 tonnes  │   │
│ │           └─┘ │ │               │   │ ₹3,200-3,500       │   │
│ │ ₹2600         └─┘               │   │ Status: Pending     │   │
│ │   Jan Feb Mar Apr               │   │                     │   │
│ └─────────────────────────────────┘   │ [+ Add New Intent]  │   │
│                                       └─────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

#### 3.3 Storage Provider Portal Wireframes

**Storage Management Dashboard**
```
┌─────────────────────────────────────────────────────────────────┐
│ Storage Provider Dashboard                      Settings ⚙️     │
├─────────────────────────────────────────────────────────────────┤
│ My Facilities                                                   │
│                                                                 │
│ ┌─────────────────────────────────────────────────────────────┐ │
│ │ 🏪 Cold Storage Unit A - Pune                               │ │
│ │ Capacity: 500 tonnes | Occupied: 320 tonnes (64%)          │ │
│ │ Rate: ₹15/quintal/month | Revenue: ₹48,000/month           │ │
│ │ [📅 View Calendar] [📊 Analytics] [✏️ Edit]                │ │
│ └─────────────────────────────────────────────────────────────┘ │
│                                                                 │
│ ┌─────────────────────────────────────────────────────────────┐ │
│ │ 🏪 Dry Storage Unit B - Nashik                              │ │
│ │ Capacity: 1000 tonnes | Occupied: 750 tonnes (75%)         │ │
│ │ Rate: ₹8/quintal/month | Revenue: ₹60,000/month            │ │
│ │ [📅 View Calendar] [📊 Analytics] [✏️ Edit]                │ │
│ └─────────────────────────────────────────────────────────────┘ │
│                                                                 │
├─────────────────────────────────────────────────────────────────┤
│ Booking Calendar                          Recent Bookings      │
│                                                                 │
│ ┌─────────────────────────────────────┐ ┌─────────────────────┐ │
│ │     📅 April 2024                   │ │ Farmer: Ram Kumar   │ │
│ │                                     │ │ Crop: Wheat         │ │
│ │ S  M  T  W  T  F  S                 │ │ Quantity: 50 tonnes │ │
│ │ 1  2  3  4  5  6  7                 │ │ Duration: 3 months  │ │
│ │ 8  9 10 11 12 13 14                 │ │ Status: Confirmed   │ │
│ │15 16 17 18 19 20 21                 │ │                     │ │
│ │22 23 24 25 26 27 28                 │ │ Farmer: Sita Devi   │ │
│ │29 30                                │ │ Crop: Rice          │ │
│ │                                     │ │ Quantity: 25 tonnes │ │
│ │ 🟢 Available 🟡 Partial 🔴 Full    │ │ Duration: 2 months  │ │
│ └─────────────────────────────────────┘ │ Status: Pending     │ │
│                                         └─────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

#### 3.4 Admin Monitoring Portal Wireframes

**System Analytics Dashboard**
```
┌─────────────────────────────────────────────────────────────────┐
│ Krishi Brain - Admin Portal                    Admin: Rajesh    │
├─────────────────────────────────────────────────────────────────┤
│ System Health                                                   │
│                                                                 │
│ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ │
│ │ Active Users│ │ API Uptime  │ │ Avg Response│ │ Daily Recs  │ │
│ │ 45,230      │ │ 99.8%       │ │ 2.3s        │ │ 12,450      │ │
│ │ 📈 +5.2%    │ │ 🟢 Healthy  │ │ 🟡 OK       │ │ 📈 +8.1%    │ │
│ └─────────────┘ └─────────────┘ └─────────────┘ └─────────────┘ │
│                                                                 │
├─────────────────────────────────────────────────────────────────┤
│ Pending Approvals                    AI Audit Trail             │
│                                                                 │
│ ┌─────────────────────────────────┐ ┌─────────────────────────┐ │
│ │ 🏪 Storage Providers (3)        │ │ Recent AI Decisions     │ │
│ │ • Cold Storage - Mumbai         │ │                         │ │
│ │ • Dry Storage - Delhi           │ │ Farmer ID: F12345       │ │
│ │ • Warehouse - Chennai           │ │ Query: Crop for 5 acres │ │
│ │                                 │ │ Recommendation: Maize   │ │
│ │ 🚚 Buyers (2)                   │ │ Confidence: 87%         │ │
│ │ • Mandi Trader - Punjab         │ │ Risk Factors: Weather   │ │
│ │ • Food Processor - Karnataka    │ │ Explanation: Generated  │ │
│ │                                 │ │                         │ │
│ │ [Review All]                    │ │ [View Full Audit]       │ │
│ └─────────────────────────────────┘ └─────────────────────────┘ │
│                                                                 │
├─────────────────────────────────────────────────────────────────┤
│ Usage Analytics                                                 │
│                                                                 │
│ ┌─────────────────────────────────────────────────────────────┐ │
│ │ 📊 Voice Queries by Language                                │ │
│ │                                                             │ │
│ │ Hindi:     ████████████████████████████████████ 65%        │ │
│ │ Telugu:    ████████████████████ 15%                        │ │
│ │ Tamil:     ████████████ 8%                                 │ │
│ │ Bengali:   ████████ 6%                                     │ │
│ │ Marathi:   ████ 3%                                         │ │
│ │ Others:    ██ 3%                                           │ │
│ └─────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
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
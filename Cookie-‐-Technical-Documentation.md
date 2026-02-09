# Cookie - Technical Documentation

## Overview

**Cookie** is a full-stack AI-powered cooking assistant that transforms YouTube videos into interactive cooking experiences. This document covers the technical architecture, tech stack, and implementation details.

---

## Tech Stack

### Frontend

| Category | Technology | Purpose |
|----------|-----------|---------|
| **Framework** | React 18 + TypeScript | UI components and type safety |
| **Build Tool** | Vite 6 | Fast development and optimized builds |
| **Styling** | Tailwind CSS 3.4 | Utility-first CSS framework |
| **UI Components** | Radix UI + shadcn/ui | Accessible, unstyled components |
| **Icons** | Lucide React + MUI Icons | Comprehensive icon library |
| **State Management** | React Context + Hooks | Global state for auth, subscriptions, app state |
| **HTTP Client** | Fetch API | RESTful API communication |
| **Voice/Speech** | Web Speech API | Voice commands and text-to-speech |

**Key Frontend Dependencies:**
```json
{
  "@radix-ui/*": "Various versions",     // Headless UI primitives
  "@revenuecat/purchases-js": "^1.25.0", // Subscription management
  "appwrite": "^22.0.0",                  // Backend-as-a-Service
  "react": "^18.3.1",                     // UI framework
  "tailwindcss": "^3.4.16",               // Styling
  "lucide-react": "^0.469.0",             // Icons
  "typescript": "^5.6.2"                  // Type safety
}
```

### Backend

| Category | Technology | Purpose |
|----------|-----------|---------|
| **Runtime** | Node.js 20+ | JavaScript runtime |
| **Framework** | Express.js | RESTful API server |
| **Language** | TypeScript | Type-safe backend code |
| **AI Services** | OpenAI GPT-4 + Google Gemini 1.5 | Recipe extraction & chat |
| **BaaS** | Appwrite | Authentication, database, storage |
| **Video Processing** | ytdl-core + youtube-transcript | YouTube data extraction |
| **Development** | tsx (watch mode) | Hot-reload TypeScript execution |

**Key Backend Dependencies:**
```json
{
  "express": "^4.19.2",                   // Web server framework
  "openai": "^4.28.0",                    // GPT-4 API client
  "@google/generative-ai": "^0.24.1",     // Gemini API client
  "@distube/ytdl-core": "^4.16.12",       // YouTube video metadata
  "youtube-transcript": "^1.2.1",         // Extract video transcripts
  "node-appwrite": "^22.0.0",             // Backend SDK for Appwrite
  "multer": "^1.4.5-lts.1",               // File upload middleware
  "cors": "^2.8.5",                       // Cross-origin requests
  "dotenv": "^16.4.5"                     // Environment variables
}
```

### Infrastructure & Services

| Service | Purpose | Tier |
|---------|---------|------|
| **Appwrite** | Authentication, Database, Storage | Self-hosted/Cloud |
| **RevenueCat** | Subscription management & payments | Test/Production |
| **OpenAI** | Recipe extraction from transcripts | API |
| **Google Gemini** | AI chat assistant & substitutions | API |
| **YouTube API** | Video metadata (via ytdl-core) | Free |

---

## Architecture

### High-Level Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                        Client (Browser)                       │
│                                                                │
│  ┌─────────────────────────────────────────────────────────┐ │
│  │              React App (Vite)                           │ │
│  │                                                           │ │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐ │ │
│  │  │ UI Components│  │   Contexts   │  │   Services   │ │ │
│  │  │              │  │              │  │              │ │ │
│  │  │ - Screens    │  │ - Auth       │  │ - API Client │ │ │
│  │  │ - UI Kit     │  │ - RevenueCat │  │ - Appwrite   │ │ │
│  │  │ - Forms      │  │ - App State  │  │ - RevenueCat │ │ │
│  │  └──────────────┘  └──────────────┘  └──────────────┘ │ │
│  └─────────────────────────────────────────────────────────┘ │
└────────────────────────┬─────────────────────────────────────┘
                         │
                         │ REST API (JSON)
                         │
┌────────────────────────▼─────────────────────────────────────┐
│                   Backend Server (Express)                    │
│                     http://localhost:3001                     │
│                                                                │
│  ┌─────────────────────────────────────────────────────────┐ │
│  │                      API Routes                          │ │
│  │                                                           │ │
│  │  /api/recipes     /api/sessions    /api/youtube         │ │
│  │  /api/chat        /api/limits      /api/substitutions   │ │
│  └───────────────────────┬───────────────────────────────────┘ │
│                          │                                     │
│  ┌───────────────────────▼───────────────────────────────────┐ │
│  │                    Controllers                            │ │
│  │  - Recipe Controller  - Session Controller               │ │
│  │  - Chat Controller    - Upload Controller                │ │
│  └───────────────────────┬───────────────────────────────────┘ │
│                          │                                     │
│  ┌───────────────────────▼───────────────────────────────────┐ │
│  │                     Services                              │ │
│  │                                                           │ │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │ │
│  │  │   YouTube    │  │     Chat     │  │ Substitution │  │ │
│  │  │   Service    │  │   Service    │  │   Service    │  │ │
│  │  │              │  │              │  │              │  │ │
│  │  │ - Transcript │  │ - AI Chat    │  │ - AI Suggest │  │ │
│  │  │ - Metadata   │  │ - Context    │  │ - Ratios     │  │ │
│  │  └──────────────┘  └──────────────┘  └──────────────┘  │ │
│  │                                                           │ │
│  │  ┌──────────────┐                                        │ │
│  │  │   Recipe     │                                        │ │
│  │  │  Extraction  │                                        │ │
│  │  │              │                                        │ │
│  │  │ - Parse Text │                                        │ │
│  │  │ - OpenAI GPT │                                        │ │
│  │  └──────────────┘                                        │ │
│  └─────────────────────────────────────────────────────────┘ │
└────────────────────────┬─────────────────────────────────────┘
                         │
                         │ API Calls
                         │
┌────────────────────────▼─────────────────────────────────────┐
│                    External Services                          │
│                                                                │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐       │
│  │   Appwrite   │  │    OpenAI    │  │    Gemini    │       │
│  │              │  │              │  │              │       │
│  │ - Auth       │  │ - GPT-4      │  │ - Chat       │       │
│  │ - Database   │  │ - Extraction │  │ - Substitut. │       │
│  │ - Storage    │  └──────────────┘  └──────────────┘       │
│  └──────────────┘                                            │
│                                                                │
│  ┌──────────────┐  ┌──────────────┐                         │
│  │ RevenueCat   │  │   YouTube    │                         │
│  │              │  │              │                         │
│  │ - Purchases  │  │ - Videos     │                         │
│  │ - Subscript. │  │ - Transcripts│                         │
│  └──────────────┘  └──────────────┘                         │
└──────────────────────────────────────────────────────────────┘
```

### Directory Structure

```
cookie/
├── src/                          # Frontend source code
│   ├── main.tsx                  # React entry point
│   ├── api/
│   │   └── client.ts             # API client with fetch wrappers
│   ├── lib/
│   │   ├── appwrite.ts           # Appwrite client configuration
│   │   ├── authService.ts        # Authentication service
│   │   ├── revenuecat.ts         # RevenueCat SDK wrapper
│   │   └── RevenueCatContext.tsx # Subscription state management
│   ├── app/
│   │   ├── App.tsx               # Main app component & routing
│   │   └── components/           # All screen components
│   │       ├── HomeScreen.tsx
│   │       ├── LoginScreen.tsx
│   │       ├── PaywallScreen.tsx
│   │       ├── CookModeScreen.tsx
│   │       └── ...
│   └── styles/                   # CSS and theme files
│
├── server/                       # Backend source code
│   ├── src/
│   │   ├── index.ts              # Express server entry point
│   │   ├── config/
│   │   │   └── appwrite.ts       # Backend Appwrite client
│   │   ├── routes/               # API route definitions
│   │   │   ├── recipes.ts
│   │   │   ├── sessions.ts
│   │   │   ├── chat.ts
│   │   │   ├── youtube.ts
│   │   │   ├── substitutions.ts
│   │   │   └── limits.ts
│   │   ├── controllers/          # Request handlers
│   │   │   ├── recipeController.ts
│   │   │   ├── sessionController.ts
│   │   │   ├── chatController.ts
│   │   │   └── uploadController.ts
│   │   ├── services/             # Business logic
│   │   │   ├── youtubeService.ts
│   │   │   ├── chatService.ts
│   │   │   ├── recipeExtraction.ts
│   │   │   └── substitutionService.ts
│   │   └── models/               # Data models & types
│   │       ├── types.ts
│   │       └── database.ts
│   └── package.json
│
├── package.json                  # Frontend dependencies
├── vite.config.ts                # Vite configuration
├── tsconfig.json                 # TypeScript config
└── tailwind.config.js            # Tailwind CSS config
```

---

## Data Flow: Recipe Extraction

```
┌──────────────┐
│   User       │ Pastes YouTube URL
└──────┬───────┘
       │
       ▼
┌──────────────────────────────────────────────────────────┐
│  HomeScreen.tsx                                           │
│  - Validates URL                                          │
│  - Shows loading state                                    │
└────────────────────────┬─────────────────────────────────┘
                         │
                         │ extractRecipe(videoUrl)
                         ▼
┌──────────────────────────────────────────────────────────┐
│  API Client (/src/api/client.ts)                         │
│  POST /api/recipes/extract                               │
│  Body: { videoUrl, userId }                              │
└────────────────────────┬─────────────────────────────────┘
                         │
                         │ HTTP Request
                         ▼
┌──────────────────────────────────────────────────────────┐
│  Backend: recipeController.ts                            │
│  - Validates request                                      │
│  - Checks usage limits (free tier)                       │
└────────────────────────┬─────────────────────────────────┘
                         │
                         │ extractRecipe(url)
                         ▼
┌──────────────────────────────────────────────────────────┐
│  recipeExtraction.ts                                     │
│  1. Extract video ID from URL                            │
│  2. Get video metadata (title, channel)                  │
└────────────────────────┬─────────────────────────────────┘
                         │
                         │ getTranscript(videoId)
                         ▼
┌──────────────────────────────────────────────────────────┐
│  youtubeService.ts                                       │
│  - Uses youtube-transcript library                       │
│  - Fetches full transcript with timestamps               │
│  - Returns text content                                  │
└────────────────────────┬─────────────────────────────────┘
                         │
                         │ transcript text
                         ▼
┌──────────────────────────────────────────────────────────┐
│  recipeExtraction.ts (OpenAI)                           │
│  - Constructs prompt with transcript                     │
│  - Calls GPT-4 with structured output                    │
│  - Parses JSON response                                  │
│  - Extracts: title, ingredients, steps, time             │
└────────────────────────┬─────────────────────────────────┘
                         │
                         │ Recipe object
                         ▼
┌──────────────────────────────────────────────────────────┐
│  database.ts                                             │
│  - Saves to Appwrite Database                            │
│  - Returns recipe with ID                                │
└────────────────────────┬─────────────────────────────────┘
                         │
                         │ HTTP Response (JSON)
                         ▼
┌──────────────────────────────────────────────────────────┐
│  Frontend: RecipeExtractedScreen.tsx                     │
│  - Displays recipe details                               │
│  - Shows ingredient list (editable)                      │
│  - Kitchen Check button                                  │
└──────────────────────────────────────────────────────────┘
```

---

## RevenueCat Implementation

### Architecture Overview

RevenueCat handles all subscription logic, payments, and cross-platform user tracking. The implementation consists of:

1. **SDK Service Layer** (`revenuecat.ts`) - Low-level SDK wrapper
2. **React Context** (`RevenueCatContext.tsx`) - Global state management
3. **UI Components** - Paywall and subscription management screens

### 1. RevenueCat Service Layer

**File:** [src/lib/revenuecat.ts](src/lib/revenuecat.ts)

#### Initialization

```typescript
import { Purchases, LogLevel } from '@revenuecat/purchases-js';

const REVENUECAT_API_KEY = import.meta.env.VITE_REVENUECAT_API_KEY;
const ENTITLEMENT_ID = 'cookie Pro';

let purchasesInstance: Purchases | null = null;

// Initialize SDK with user ID
export async function initializeRevenueCat(appUserId?: string): Promise<void> {
  // Check if API key is configured
  if (!REVENUECAT_API_KEY) {
    console.warn('RevenueCat not configured');
    isRevenueCatAvailable = false;
    return;
  }

  // If already initialized, change user instead of reconfiguring
  if (purchasesInstance) {
    const instance = Purchases.getSharedInstance();
    await instance.changeUser(appUserId || 'anonymous');
  } else {
    // First-time initialization
    purchasesInstance = Purchases.configure({
      apiKey: REVENUECAT_API_KEY,
      appUserId: appUserId || 'anonymous',
    });
  }

  Purchases.setLogLevel(LogLevel.Error);
  isRevenueCatAvailable = true;
}
```

**Key Features:**
- Singleton pattern for SDK instance
- Graceful fallback when API key missing
- User switching without reconfiguration
- Anonymous user support

#### Subscription Checking

```typescript
export async function hasActiveSubscription(): Promise<boolean> {
  const customerInfo = await getCustomerInfo();
  const hasEntitlement = typeof customerInfo.entitlements.active[ENTITLEMENT_ID] !== 'undefined';
  return hasEntitlement;
}

export async function getSubscriptionStatus(): Promise<{
  isActive: boolean;
  expirationDate: Date | null;
  productIdentifier: string | null;
  willRenew: boolean;
  isInGracePeriod: boolean;
}> {
  const customerInfo = await getCustomerInfo();
  const entitlement = customerInfo.entitlements.active[ENTITLEMENT_ID];
  
  if (!entitlement) {
    return {
      isActive: false,
      expirationDate: null,
      productIdentifier: null,
      willRenew: false,
      isInGracePeriod: false,
    };
  }

  return {
    isActive: true,
    expirationDate: entitlement.expirationDate ? new Date(entitlement.expirationDate) : null,
    productIdentifier: entitlement.productIdentifier,
    willRenew: entitlement.willRenew,
    isInGracePeriod: false,
  };
}
```

#### Product Offerings

```typescript
export async function getOfferings(): Promise<{
  current: Offering | null;
  all: Record<string, Offering>;
} | null> {
  const instance = Purchases.getSharedInstance();
  const offerings = await instance.getOfferings();
  
  if (!offerings.current) return null;
  
  return offerings;
}
```

#### Purchase Flow

```typescript
export async function purchasePackage(pkg: Package): Promise<{
  customerInfo: CustomerInfo;
}> {
  console.log('💳 Initiating purchase for:', pkg.identifier);
  
  const instance = Purchases.getSharedInstance();
  const { customerInfo } = await instance.purchasePackage(pkg);
  
  console.log('✅ Purchase successful!');
  return { customerInfo };
}
```

**Error Handling:**
- User cancellation detection
- Already purchased detection
- Generic error fallback with user-friendly messages

#### User Management

```typescript
// Associate purchases with user ID (cross-platform tracking)
export async function loginUser(userId: string): Promise<CustomerInfo> {
  const instance = Purchases.getSharedInstance();
  const customerInfo = await instance.changeUser(userId);
  return customerInfo;
}

// Switch to anonymous user
export async function logoutUser(): Promise<CustomerInfo> {
  const instance = Purchases.getSharedInstance();
  const anonymousId = Purchases.generateRevenueCatAnonymousAppUserId();
  const customerInfo = await instance.changeUser(anonymousId);
  return customerInfo;
}
```

---

### 2. React Context Provider

**File:** [src/lib/RevenueCatContext.tsx](src/lib/RevenueCatContext.tsx)

#### Context Structure

```typescript
interface RevenueCatContextType {
  // State
  isInitialized: boolean;
  isLoading: boolean;
  customerInfo: CustomerInfo | null;
  offerings: { current: Offering | null; all: Record<string, Offering> } | null;
  isPro: boolean;
  error: string | null;
  
  // Actions
  refreshCustomerInfo: () => Promise<void>;
  refreshOfferings: () => Promise<void>;
  checkSubscription: () => Promise<boolean>;
  restorePurchases: () => Promise<void>;
}
```

#### Provider Implementation

```typescript
export function RevenueCatProvider({ 
  children, 
  appUserId 
}: RevenueCatProviderProps) {
  const [isInitialized, setIsInitialized] = useState(false);
  const [isLoading, setIsLoading] = useState(true);
  const [customerInfo, setCustomerInfo] = useState<CustomerInfo | null>(null);
  const [offerings, setOfferings] = useState<...>(null);
  const [isPro, setIsPro] = useState(false);
  const [error, setError] = useState<string | null>(null);

  // Initialize on mount
  useEffect(() => {
    const init = async () => {
      await initializeRevenueCat(appUserId);
      await loadCustomerInfo();
      await loadOfferings();
      setIsInitialized(true);
      setIsLoading(false);
    };
    init();
  }, [appUserId]);

  // Check subscription status
  const checkSubscription = useCallback(async () => {
    const hasActive = await hasActiveSubscription();
    setIsPro(hasActive);
    return hasActive;
  }, []);

  return (
    <RevenueCatContext.Provider value={{
      isInitialized,
      isLoading,
      customerInfo,
      offerings,
      isPro,
      error,
      refreshCustomerInfo,
      refreshOfferings,
      checkSubscription,
      restorePurchases,
    }}>
      {children}
    </RevenueCatContext.Provider>
  );
}
```

#### Custom Hooks

```typescript
// Full context access
export function useRevenueCat(): RevenueCatContextType {
  const context = useContext(RevenueCatContext);
  if (!context) {
    throw new Error('useRevenueCat must be used within RevenueCatProvider');
  }
  return context;
}

// Quick boolean check (most common use case)
export function useIsPro(): boolean {
  const { isPro } = useRevenueCat();
  return isPro;
}

// Detailed subscription info
export function useSubscriptionStatus() {
  const { isPro, customerInfo } = useRevenueCat();
  // ... parse and return detailed status
}
```

---

### 3. Integration in App

**File:** [src/app/App.tsx](src/app/App.tsx)

```typescript
function App() {
  const [currentUser, setCurrentUser] = useState<User | null>(null);

  return (
    <RevenueCatProvider appUserId={currentUser?.username}>
      <div className="app-container">
        {/* App content */}
      </div>
    </RevenueCatProvider>
  );
}
```

**Key Points:**
- Provider wraps entire app
- User ID passed from auth context
- Updates when user logs in/out

---

### 4. Paywall Screen

**File:** [src/app/components/PaywallScreen.tsx](src/app/components/PaywallScreen.tsx)

#### Product Selection UI

```typescript
function PaywallScreen({ onClose, onPurchaseComplete }: PaywallScreenProps) {
  const { offerings, refreshCustomerInfo } = useRevenueCat();
  const [selectedPackage, setSelectedPackage] = useState<Package | null>(null);
  const [isPurchasing, setIsPurchasing] = useState(false);

  useEffect(() => {
    // Auto-select yearly package (best value)
    if (offerings?.current?.availablePackages) {
      const yearlyPkg = offerings.current.availablePackages.find(
        pkg => pkg.identifier === '$rc_annual'
      );
      if (yearlyPkg) setSelectedPackage(yearlyPkg);
    }
  }, [offerings]);

  const handlePurchase = async () => {
    if (!selectedPackage) return;
    
    setIsPurchasing(true);
    try {
      await purchasePackage(selectedPackage);
      await refreshCustomerInfo();
      onPurchaseComplete?.();
      onClose();
    } catch (error) {
      // Handle error
    } finally {
      setIsPurchasing(false);
    }
  };

  return (
    <div className="paywall-modal">
      {/* Product cards with radio selection */}
      {offerings?.current?.availablePackages.map(pkg => (
        <ProductCard 
          key={pkg.identifier}
          package={pkg}
          isSelected={selectedPackage?.identifier === pkg.identifier}
          onSelect={setSelectedPackage}
        />
      ))}
      
      <button onClick={handlePurchase} disabled={isPurchasing}>
        {isPurchasing ? 'Processing...' : 'Subscribe Now'}
      </button>
    </div>
  );
}
```

#### Features List

```typescript
const PREMIUM_FEATURES = [
  '✨ Unlimited AI conversations with Sage',
  '🎯 Advanced recipe extraction',
  '📝 Unlimited recipe saves',
  '🍳 Priority cooking assistance',
  '🔄 Sync across all devices',
  '🎨 Exclusive premium features',
  '💎 Ad-free experience',
];
```

---

### 5. Subscription Management Screen

**File:** [src/app/components/SubscriptionManagementScreen.tsx](src/app/components/SubscriptionManagementScreen.tsx)

#### Free User View

```typescript
if (!isPro) {
  return (
    <div className="subscription-screen">
      <h2>Upgrade to Cookie Pro</h2>
      <ul>
        {PREMIUM_FEATURES.map(feature => (
          <li key={feature}>{feature}</li>
        ))}
      </ul>
      <button onClick={() => setShowPaywall(true)}>
        Upgrade to Pro
      </button>
    </div>
  );
}
```

#### Pro User View

```typescript
const subscriptionStatus = useSubscriptionStatus();

return (
  <div className="subscription-screen">
    <h2>Cookie Pro Subscription</h2>
    
    <div className="current-plan">
      <p>Plan: {subscriptionStatus.productIdentifier}</p>
      {subscriptionStatus.expirationDate && (
        <p>Renews: {format(subscriptionStatus.expirationDate, 'MMM dd, yyyy')}</p>
      )}
      <p>Auto-Renewal: {subscriptionStatus.willRenew ? 'On' : 'Off'}</p>
    </div>

    <button onClick={refreshCustomerInfo}>
      Refresh Subscription
    </button>

    <a href="https://apps.apple.com/account/subscriptions">
      Manage in App Store
    </a>
  </div>
);
```

---

### 6. Usage Throughout App

#### Protecting Premium Features

```typescript
// In any component
function ChatScreen() {
  const isPro = useIsPro();
  const [messageCount, setMessageCount] = useState(0);
  const FREE_MESSAGE_LIMIT = 20;

  const handleSendMessage = async (message: string) => {
    if (!isPro && messageCount >= FREE_MESSAGE_LIMIT) {
      // Show paywall
      setShowPaywall(true);
      return;
    }
    
    // Send message
    // ...
  };
}
```

#### Conditional UI

```typescript
function RecipeExtractedScreen() {
  const isPro = useIsPro();

  return (
    <div>
      {isPro && <div className="pro-badge">PRO</div>}
      
      <button disabled={!isPro && extractionCount >= 5}>
        {isPro ? 'Extract Recipe' : `Extract Recipe (${extractionCount}/5)`}
      </button>
    </div>
  );
}
```

---

### 7. Environment Configuration

**.env (Frontend)**
```env
VITE_REVENUECAT_API_KEY=test_oiRZRhUameyvIFYFotNHSIwydGE
```

**RevenueCat Dashboard Configuration:**
1. **Entitlement:** `cookie Pro`
2. **Products:**
   - `monthly` - $6.99/month
   - `yearly` - $49.99/year
   - `lifetime` - $99.99 (one-time)
3. **Offerings:** Default offering with all three packages
4. **Test Environment:** Using test API key for development

---

### 8. Purchase Flow Diagram

```
User                    Frontend                  RevenueCat SDK            RevenueCat Server
 │                         │                           │                          │
 │ Clicks "Upgrade"        │                           │                          │
 ├────────────────────────>│                           │                          │
 │                         │                           │                          │
 │                         │ Show Paywall              │                          │
 │                         │ Load offerings            │                          │
 │                         ├──────────────────────────>│                          │
 │                         │                           │ GET /offerings           │
 │                         │                           ├─────────────────────────>│
 │                         │                           │                          │
 │                         │                           │<─────────────────────────┤
 │                         │<──────────────────────────┤    Products & Prices     │
 │                         │    Display products       │                          │
 │<────────────────────────┤                           │                          │
 │                         │                           │                          │
 │ Selects "Yearly"        │                           │                          │
 ├────────────────────────>│                           │                          │
 │                         │                           │                          │
 │ Clicks "Subscribe Now"  │                           │                          │
 ├────────────────────────>│                           │                          │
 │                         │ purchasePackage(pkg)      │                          │
 │                         ├──────────────────────────>│                          │
 │                         │                           │ POST /purchase           │
 │                         │                           ├─────────────────────────>│
 │                         │                           │                          │
 │                         │                           │  Process payment         │
 │                         │                           │  Create entitlement      │
 │                         │                           │                          │
 │                         │                           │<─────────────────────────┤
 │                         │<──────────────────────────┤    CustomerInfo          │
 │                         │    Purchase success       │                          │
 │                         │                           │                          │
 │                         │ refreshCustomerInfo()     │                          │
 │                         ├──────────────────────────>│                          │
 │                         │                           │ GET /customer            │
 │                         │                           ├─────────────────────────>│
 │                         │                           │<─────────────────────────┤
 │                         │<──────────────────────────┤    Updated Info          │
 │                         │                           │                          │
 │                         │ Update isPro = true       │                          │
 │                         │ Close paywall             │                          │
 │<────────────────────────┤                           │                          │
 │  "You're now Pro!"      │                           │                          │
```

---

## API Endpoints

### Recipe Extraction

**Endpoint:** `POST /api/recipes/extract`

**Request:**
```json
{
  "videoUrl": "https://youtube.com/watch?v=...",
  "userId": "user123"
}
```

**Response:**
```json
{
  "id": "recipe_abc123",
  "title": "Classic Chocolate Chip Cookies",
  "videoUrl": "https://youtube.com/watch?v=...",
  "videoTitle": "How to Make Perfect Cookies",
  "channel": "Baking Channel",
  "ingredients": [
    {
      "id": "ing_1",
      "name": "All-purpose flour",
      "amount": "2 cups",
      "category": "dry"
    }
  ],
  "steps": [
    {
      "id": "step_1",
      "instruction": "Preheat oven to 375°F",
      "duration": 5,
      "order": 1
    }
  ],
  "totalTime": 45,
  "createdAt": "2026-02-09T..."
}
```

### AI Chat

**Endpoint:** `POST /api/chat`

**Request:**
```json
{
  "message": "How do I know when the cookies are done?",
  "conversationHistory": [...],
  "recipeContext": {...}
}
```

**Response:**
```json
{
  "reply": "Cookies are done when the edges are golden brown...",
  "timestamp": "2026-02-09T..."
}
```

### Substitutions

**Endpoint:** `POST /api/substitutions/suggest`

**Request:**
```json
{
  "ingredientName": "Heavy cream",
  "amount": "1 cup",
  "recipeTitle": "Alfredo Sauce"
}
```

**Response:**
```json
{
  "ingredient": "Heavy cream",
  "amount": "1 cup",
  "substitutes": [
    {
      "name": "Milk + Butter",
      "ratio": "1:1 (mix 1 cup milk + 2 tbsp butter)",
      "difficulty": "Easy",
      "notes": "Slightly thinner texture but works great"
    }
  ]
}
```

---

## Authentication Flow (Appwrite)

### User Registration

```typescript
// Frontend: authService.ts
async register(username: string, email: string, password: string): Promise<User> {
  // 1. Create Appwrite account
  const response = await account.create(
    ID.unique(),
    email,
    password,
    username
  );

  // 2. Auto-login after registration
  await account.createEmailPasswordSession(email, password);

  // 3. Save user profile to database
  await databases.createDocument(
    DATABASE_ID,
    COLLECTIONS.USERS,
    ID.unique(),
    {
      userId: response.$id,
      username,
      email,
      avatar: null,
      createdAt: new Date().toISOString(),
    }
  );

  // 4. Initialize RevenueCat with user ID
  await initializeRevenueCat(username);

  return user;
}
```

### Session Management

```typescript
// Check for existing session on app load
async getCurrentUser(): Promise<User | null> {
  try {
    const account = await account.get();
    
    // Fetch user profile from database
    const userDocs = await databases.listDocuments(
      DATABASE_ID,
      COLLECTIONS.USERS,
      [Query.equal('userId', account.$id)]
    );

    if (userDocs.documents.length === 0) return null;

    return {
      id: account.$id,
      username: userDocs.documents[0].username,
      email: account.email,
      avatar: userDocs.documents[0].avatar,
      createdAt: userDocs.documents[0].createdAt,
    };
  } catch (error) {
    return null; // No active session
  }
}
```

---

## Database Schema (Appwrite)

### Collections

#### Users Collection
```typescript
{
  userId: string;      // Appwrite account ID
  username: string;    // Display name
  email: string;       // Email address
  avatar: string?;     // Profile picture URL
  createdAt: string;   // ISO timestamp
}
```

#### Recipes Collection
```typescript
{
  id: string;
  title: string;
  videoUrl: string;
  videoTitle: string;
  channel: string;
  ingredients: Ingredient[];
  steps: Step[];
  totalTime: number;
  userId: string;
  createdAt: string;
}
```

#### Sessions Collection
```typescript
{
  id: string;
  recipeId: string;
  userId: string;
  status: 'active' | 'completed' | 'abandoned';
  currentStep: number;
  checkedIngredients: string[];
  startedAt: string;
  completedAt: string?;
}
```

#### Usage Limits Collection
```typescript
{
  userId: string;
  recipeExtractions: number;
  chatMessages: number;
  substitutionRequests: number;
  lastReset: string;
}
```

---

## Deployment

### Frontend (Vite Build)

```bash
# Build for production
npm run build

# Output: dist/ directory
# Deploy to: Vercel, Netlify, or static hosting
```

### Backend (Node.js)

```bash
# Build TypeScript
cd server
npm run build

# Start production server
npm start

# Or use PM2 for process management
pm2 start dist/index.js --name cookie-api
```

### Environment Variables

**Frontend (.env.production):**
```env
VITE_API_URL=https://api.cookieapp.com
VITE_APPWRITE_ENDPOINT=https://cloud.appwrite.io/v1
VITE_APPWRITE_PROJECT_ID=your_project_id
VITE_REVENUECAT_API_KEY=your_production_key
```

**Backend (.env.production):**
```env
NODE_ENV=production
PORT=3001
FRONTEND_URL=https://cookieapp.com
OPENAI_API_KEY=sk-prod-...
GEMINI_API_KEY=your_prod_key
APPWRITE_ENDPOINT=https://cloud.appwrite.io/v1
APPWRITE_PROJECT_ID=your_project_id
APPWRITE_API_KEY=your_api_key
```

---

## Performance Optimizations

### Frontend
- **Code Splitting**: Lazy load screens with React.lazy()
- **Image Optimization**: Use WebP format with fallbacks
- **Bundle Size**: Tree-shaking with Vite
- **Caching**: Service Worker for offline support (future)

### Backend
- **Response Caching**: Cache YouTube transcripts (1 hour TTL)
- **Rate Limiting**: Protect AI endpoints from abuse
- **Connection Pooling**: Reuse HTTP connections
- **Async Processing**: Queue long-running tasks

---

## Security

### API Security
- **CORS**: Whitelist frontend domains only
- **Rate Limiting**: 100 requests/minute per IP
- **Input Validation**: Sanitize all user inputs
- **API Keys**: Store in environment variables

### Authentication
- **Appwrite Sessions**: HTTP-only cookies
- **Password Requirements**: Min 8 characters
- **Session Timeout**: 30 days
- **OAuth**: Google/Apple sign-in (future)

### Payment Security
- **RevenueCat**: PCI-compliant payment processing
- **No Card Storage**: All handled by RevenueCat/Stripe
- **Webhook Validation**: Verify RevenueCat signatures

---

## Testing

### Frontend Testing
```bash
# Unit tests (future)
npm test

# E2E tests with Playwright (future)
npm run test:e2e
```

### Backend Testing
```bash
# Test API endpoints
./test-api.sh

# Manual testing
curl -X POST http://localhost:3001/api/recipes/extract \
  -H "Content-Type: application/json" \
  -d '{"videoUrl": "https://youtube.com/watch?v=..."}'
```

---

## Monitoring & Analytics

### Revenue Metrics (RevenueCat Dashboard)
- MRR (Monthly Recurring Revenue)
- Conversion rate (free → paid)
- Churn rate
- LTV (Lifetime Value)

### Usage Metrics (To Implement)
- Recipe extractions per user
- Cook mode completion rate
- Voice command usage
- AI chat engagement

### Error Monitoring (To Implement)
- Sentry for error tracking
- API response times
- Failed payment attempts

---

## Future Technical Improvements

### Short Term
1. **Offline Support**: Cache recipes with Service Worker
2. **Push Notifications**: Remind users to cook saved recipes
3. **Image Recognition**: Extract recipes from photos
4. **Multi-language**: i18n support

### Medium Term
1. **Mobile Apps**: React Native for iOS/Android
2. **Voice Improvements**: Better speech recognition
3. **Smart Timers**: Multiple simultaneous timers
4. **Social Features**: Share recipes with friends

### Long Term
1. **AR Cooking**: Overlay instructions on real kitchen
2. **IoT Integration**: Control smart ovens/appliances
3. **Meal Planning**: AI-generated weekly meal plans
4. **Nutrition Tracking**: Calorie/macro calculations

---

## Contributing

### Development Setup

1. **Clone Repository**
```bash
git clone <repository-url>
cd cookie
```

2. **Install Dependencies**
```bash
npm install
cd server && npm install
```

3. **Configure Environment**
```bash
# Copy example env files
cp .env.example .env
cp server/.env.example server/.env

# Add your API keys
```

4. **Start Development**
```bash
# Terminal 1: Backend
npm run server

# Terminal 2: Frontend
npm run dev
```

### Code Style
- **TypeScript**: Strict mode enabled
- **Linting**: ESLint with React rules
- **Formatting**: Prettier
- **Commits**: Conventional Commits format

---

## Support & Documentation

- **Technical Docs**: See `/docs` directory
- **API Reference**: [server/README.md](server/README.md)
- **Setup Guides**: 
  - [SETUP.md](SETUP.md) - General setup
  - [APPWRITE_SETUP.md](APPWRITE_SETUP.md) - Appwrite configuration
  - [REVENUECAT_INTEGRATION.md](REVENUECAT_INTEGRATION.md) - RevenueCat details
- **Feature Docs**: [HACKATHON_FEATURES.md](HACKATHON_FEATURES.md)

---

## License

MIT License - See LICENSE file for details

---

## Contact

For technical questions or contributions, please open an issue on GitHub.

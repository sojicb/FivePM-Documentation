# FivePM — Technical Documentation

## Tech Stack

### Backend
- **Runtime**: Node.js (ES Modules)
- **Framework**: Express.js
- **ORM**: Prisma
- **Database**: PostgreSQL (Cloud SQL on GCP)
- **Authentication**: Firebase Auth (JWT token validation)
- **AI Engine**: Google Gemini Vision API (multimodal — images, video, PDF)
- **Push Notifications**: Firebase Cloud Messaging (FCM)
- **File Uploads**: Multer (memory storage)
- **Cloud Storage**: Google Cloud Storage (cooked dish photos)

### Frontend
- **Mobile Application** (handles UI, camera, file selection)
- **Firebase Auth SDK** (user authentication)
- **RevenueCat SDK** (in-app purchases & subscription management)

### Infrastructure
- **Cloud Platform**: Google Cloud Platform (GCP)
- **Compute**: Cloud Run (serverless containers)
- **Database**: Cloud SQL (managed PostgreSQL)
- **Storage**: Cloud Storage (media files)
- **Secrets**: Secret Manager (API keys, credentials)
- **CI/CD**: Cloud Build
- **Infrastructure as Code**: Pulumi (TypeScript)

---

## Architecture

### Layered Architecture

The backend follows a strict layered pattern:

\\[
\text{Routes} \rightarrow \text{Services} \rightarrow \text{Repositories} \rightarrow \text{Prisma Client} \rightarrow \text{PostgreSQL}
\\]

| Layer | Responsibility | Example |
|-------|---------------|---------|
| **Routes** | HTTP handling, request validation, response formatting | `src/routes/recipe.js` |
| **Services** | Business logic, orchestration, authorization | `src/services/recipeService.js` |
| **Repositories** | Data access, Prisma queries, transactions | `src/repositories/recipeRepository.js` |
| **DTOs** | Data transformation between layers | `src/dtos/recipeDto.js` |

Each module exports a **singleton class instance**, ensuring a single shared instance throughout the application lifecycle.

### Middleware Pipeline

Every request to `/api` passes through:

1. **`authMiddleware`** — Validates Firebase JWT token, extracts `userId`
2. **`ensureUserMiddleware`** — Creates or retrieves the user record in the database
3. **Route-specific middleware** — e.g., `requireTokens` for token-gated endpoints, `multer` for file uploads

### Asynchronous Processing Pattern

For expensive AI operations, the backend uses a fire-and-forget pattern:

```
Client Request
    │
    ├── 1. Validate input
    ├── 2. Check token balance (402 if insufficient)
    ├── 3. Deduct tokens upfront (atomic transaction)
    ├── 4. Return 200 OK immediately ──────► Client receives response
    │
    └── 5. Background processing (async IIFE)
            ├── Call Gemini Vision API
            ├── Normalize ingredients
            ├── Save recipe to database
            ├── Send FCM push notification (success)
            │
            └── On failure:
                    ├── Refund tokens (atomic transaction)
                    └── Send FCM push notification (error)
```

This keeps response times under 500ms while AI calls can take 10+ seconds.

### Error Handling

Centralized error handling via `src/middleware/errorHandler.js`:

| Error Code | HTTP Status | Description |
|-----------|-------------|-------------|
| `VALIDATION_ERROR` | 400 | Invalid input |
| `UNAUTHORIZED` | 401 | Missing/invalid auth token |
| `INSUFFICIENT_TOKENS` | 402 | Not enough tokens for the operation |
| `FORBIDDEN` | 403 | User doesn't own the resource |
| `NOT_FOUND` | 404 | Resource doesn't exist |
| `EXTERNAL_API_ERROR` | 500 | Gemini API or external service failure |

### Database Schema (Key Models)

```
User ──────┬── Subscription (1:1) ── TokenUsageLogs
           ├── Pantry (ingredients the user owns)
           ├── UserRecipe (M:N join — recipes accessible to user)
           ├── ShoppingList ── ShoppingListItems
           ├── CookedRecipePhoto
           └── Notification

Recipe ────┬── RecipeIngredient ── Ingredient (centralized master list)
           ├── UserRecipe
           ├── ShoppingListRecipe
           └── CookedRecipePhoto

Ingredient ── RecipeIngredient
           ── Pantry
           ── ShoppingListItem

SubscriptionDetails (tier metadata + RevenueCat product IDs)
```

**Centralized Ingredient System**: Both recipes and pantries reference the same `Ingredient` master table. This allows direct comparison between what a recipe needs and what a user has, enabling features like missing ingredients detection and pantry deduction.

---

## Token-Based Subscription System

### Tiers

| Tier | Monthly Tokens | Price | RevenueCat Product ID |
|------|---------------|-------|-----------------------|
| FREE | 100 | $0 | — |
| PRO | 1,500 | $7.99 | `rc_pro_monthly` |
| CHEF | 3,000 | $14.99 | `rc_chef_monthly` |

### Token Costs

| Operation | Tokens | Description |
|-----------|--------|-------------|
| `video_to_recipe` | 50 | Extract recipe from video URL |
| `image_to_recipe` | 20/image | Extract recipe from uploaded image(s) |
| `pdf_to_recipe` | 5/page | Extract recipes from PDF |
| `image_to_pantry` | 10/image | Scan pantry items from photo |

### Token Lifecycle

1. **Pre-check**: `requireTokens` middleware verifies the user has enough tokens before processing
2. **Deduction**: Tokens are deducted atomically via Prisma transaction before the AI call begins
3. **Refund**: If the AI call fails, tokens are automatically refunded via another atomic transaction
4. **Cache bypass**: Cached results (e.g., previously processed video URLs) are returned for free — no token deduction

### Lazy Period Reset

Token allowances reset monthly. Instead of using a cron job, the system checks if the current billing period has elapsed on each request and resets if needed. This eliminates the need for scheduled tasks.

---

## RevenueCat Integration

RevenueCat handles in-app purchase and subscription management **entirely on the mobile client**. The backend's role is limited to storing the mapping between subscription tiers and RevenueCat product identifiers.

### How It Works

```
┌─────────────────────────────────────────────────────┐
│                   Mobile Client                      │
│                                                     │
│  1. Fetch tier details from backend                 │
│     GET /api/subscription-details                   │
│     → receives revenue_cat_id for each tier         │
│                                                     │
│  2. Present paywall using RevenueCat SDK            │
│     → uses revenue_cat_id to identify products      │
│                                                     │
│  3. User purchases subscription via App Store /     │
│     Google Play (handled by RevenueCat)             │
│                                                     │
│  4. On successful purchase, notify backend          │
│     PUT /api/subscription/tier { tier: "PRO" }      │
│     → backend updates user's tier and token limit   │
│                                                     │
└─────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────┐
│                     Backend                          │
│                                                     │
│  • Stores revenue_cat_id per tier in                │
│    SubscriptionDetails table                        │
│  • Exposes tier metadata via REST API               │
│  • Does NOT call RevenueCat API directly            │
│  • Does NOT process payments                        │
│  • Updates user tier when mobile client confirms    │
│    a successful purchase                            │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### Backend API Endpoints

**`GET /api/subscription-details`** — Returns all tiers with their RevenueCat product IDs:
```json
{
  "success": true,
  "subscription_details": [
    {
      "id": "uuid",
      "tier": "FREE",
      "cost": 0,
      "tokens": 100,
      "benefits": ["5 recipes/month", "Basic pantry scanning"],
      "revenue_cat_id": null
    },
    {
      "id": "uuid",
      "tier": "PRO",
      "cost": 7.99,
      "tokens": 1500,
      "benefits": ["30-40 recipes/month", "Priority support"],
      "revenue_cat_id": "rc_pro_monthly"
    },
    {
      "id": "uuid",
      "tier": "CHEF",
      "cost": 14.99,
      "tokens": 3000,
      "benefits": ["60+ recipes/month", "All features unlocked"],
      "revenue_cat_id": "rc_chef_monthly"
    }
  ]
}
```

**`PUT /api/subscription/tier`** — Called by the mobile client after a successful RevenueCat purchase to update the user's tier on the backend.

### Database Schema

```prisma
model SubscriptionDetails {
  id           String           @id @default(uuid())
  tier         SubscriptionTier @unique
  cost         Float
  tokens       Int
  benefits     String[]
  revenueCatId String?          @unique @map("revenue_cat_id")
  createdAt    DateTime         @default(now())
  updatedAt    DateTime         @updatedAt
}
```

The `revenueCatId` field is:
- **Optional** (`?`) — FREE tier has no RevenueCat product
- **Unique** — prevents duplicate product ID mappings
- **Managed via API** — can be updated through `PUT /api/subscription-details/:id` without redeployment

---

## GCP Infrastructure (Pulumi)

All infrastructure is defined as code using Pulumi (TypeScript), enabling:

- **Reproducible environments**: Spin up identical dev/staging/production stacks with a single command
- **Version-controlled infrastructure**: Changes are tracked in Git alongside application code
- **Preview before deploy**: See what will change before applying
- **Rollback safety**: Revert to previous infrastructure states if needed

### Services Deployed

| GCP Service | Purpose |
|-------------|---------|
| **Cloud Run** | Hosts the Node.js/Express backend as a serverless container |
| **Cloud SQL** | Managed PostgreSQL database with automated backups |
| **Cloud Storage** | Stores user-uploaded cooked dish photos |
| **Secret Manager** | Secures API keys (Gemini, Firebase credentials) |
| **Cloud Build** | CI/CD pipeline — builds and deploys on push |

---
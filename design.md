# ThingRent - System Design & Architecture

## 1. System Overview

### 1.1 Architecture Pattern
ThingRent follows a **Clean Architecture** pattern with clear separation of concerns:
- **Frontend Layer**: React-based user interface
- **Service Layer**: Business logic and Firebase integration
- **Repository Layer**: Data access abstraction
- **Shared Layer**: Common types and interfaces

### 1.2 Technology Stack

#### Frontend Stack
```
React 18.3.1          - UI Framework
TypeScript 5.0+       - Type Safety
Vite 6.3.5            - Build Tool & Dev Server
Tailwind CSS 4.1.12   - Styling Framework
Radix UI              - Component Library
Lucide React          - Icon Library
Sonner                - Toast Notifications
```

#### Backend Stack
```
Firebase Auth         - Authentication Service
Firestore Database    - NoSQL Document Database
Cloud Storage         - File Storage Service
Cloud Functions       - Serverless Functions
Node.js 18           - Runtime Environment
```

#### Development Tools
```
ESLint               - Code Linting
Prettier             - Code Formatting
Git                  - Version Control
npm                  - Package Management
```

## 2. System Architecture

### 2.1 High-Level Architecture Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                    Client Layer (Browser)                    │
├─────────────────────────────────────────────────────────────┤
│  React Components  │  Context Providers  │  Custom Hooks    │
│  - ItemDetail      │  - AuthContext      │  - useItems      │
│  - UserProfile     │  - ThemeContext     │  - useMessages   │
│  - PostItem        │                     │  - useReviews    │
├─────────────────────────────────────────────────────────────┤
│                    Service Layer                             │
│  - AuthService     │  - ItemService      │  - BookingService│
│  - UserService     │  - ReviewService    │  - MessageService│
│  - NotificationService │ - StorageService │ - MailService   │
├─────────────────────────────────────────────────────────────┤
│                   Repository Layer                           │
│  - BaseRepository  │  - ItemRepository   │  - UserRepository│
│  - BookingRepository │ - ReviewRepository │ - MessageRepo   │
├─────────────────────────────────────────────────────────────┤
│                    Firebase Services                         │
│  Firebase Auth  │  Firestore DB  │  Cloud Storage │ Functions│
└─────────────────────────────────────────────────────────────┘
```

### 2.2 Project Structure

```
thingrentapp/
├── frontend/                    # React Application
│   ├── src/
│   │   ├── app/
│   │   │   ├── components/      # React Components
│   │   │   │   ├── thingrent/   # App-specific Components
│   │   │   │   └── ui/          # Reusable UI Components
│   │   │   ├── context/         # React Context Providers
│   │   │   ├── hooks/           # Custom React Hooks
│   │   │   └── data/            # Mock Data & Constants
│   │   ├── styles/              # CSS & Styling
│   │   └── main.tsx             # Application Entry Point
│   ├── index.html               # HTML Template
│   └── public/                  # Static Assets
├── backend/                     # Business Logic Layer
│   └── src/
│       ├── config/              # Configuration Files
│       ├── services/            # Business Logic Services
│       ├── repositories/        # Data Access Layer
│       └── utils/               # Utility Functions
├── shared/                      # Shared Types & Interfaces
│   └── types/                   # TypeScript Type Definitions
├── functions/                   # Firebase Cloud Functions
│   └── src/
│       └── index.ts             # Cloud Function Definitions
├── firebase.json                # Firebase Configuration
├── firestore.rules             # Database Security Rules
├── storage.rules               # Storage Security Rules
└── vite.config.ts              # Build Configuration
```

## 3. Data Architecture

### 3.1 Database Design (Firestore)

#### Collection Structure
```
/users/{userId}
/items/{itemId}
/bookings/{bookingId}
/reviews/{reviewId}
/notifications/{notificationId}
/messages/{messageId}
/conversations/{conversationId}
/favorites/{favoriteId}
/requests/{requestId}
/requestComments/{commentId}
/public/statistics
```

#### Data Models & Relationships

```mermaid
erDiagram
    User ||--o{ Item : owns
    User ||--o{ Booking : "rents/lends"
    User ||--o{ Review : writes
    User ||--o{ Notification : receives
    User ||--o{ Message : sends
    User ||--o{ Favorite : has
    User ||--o{ Request : creates
    
    Item ||--o{ Booking : "booked for"
    Item ||--o{ Review : "reviewed for"
    Item ||--o{ Favorite : "favorited by"
    
    Booking ||--|| Review : "generates"
    Booking ||--o{ Notification : triggers
    
    Conversation ||--o{ Message : contains
    Request ||--o{ RequestComment : has
```

### 3.2 Data Models

#### User Model
```typescript
interface User {
  id: string;                    // Firebase Auth UID
  name: string;                  // Display Name
  email: string;                 // Email Address
  avatar: string;                // Profile Image URL
  location: string;              // User Location
  phone?: string;                // Phone Number (Optional)
  bio?: string;                  // User Biography (Optional)
  rating: number;                // Average Rating (0-5)
  totalReviews: number;          // Total Reviews Received
  verified: boolean;             // Identity Verification Status
  joinedDate: Date;              // Registration Date
  totalRentals: number;          // Completed Rentals Count
  trustScore: number;            // Calculated Trust Score
  createdAt: Date;               // Record Creation Time
  updatedAt: Date;               // Last Update Time
}
```

#### Item Model
```typescript
interface Item {
  id: string;                    // Unique Item ID
  title: string;                 // Item Title
  description: string;           // Item Description
  category: string;              // Item Category
  pricePerDay: number;           // Daily Rental Price
  pricePerWeek: number;          // Weekly Rental Price
  pricePerMonth: number;         // Monthly Rental Price
  images: string[];              // Image URLs Array
  ownerId: string;               // Owner User ID
  ownerName: string;             // Owner Display Name
  ownerAvatar: string;           // Owner Avatar URL
  location: string;              // Item Location
  coordinates?: {                // GPS Coordinates (Optional)
    lat: number;
    lng: number;
  };
  rating: number;                // Average Item Rating
  reviewCount: number;           // Total Reviews Count
  available: boolean;            // Availability Status
  deposit: number;               // Security Deposit Amount
  condition: string;             // Item Condition
  features: string[];            // Item Features Array
  createdAt: Date;               // Listing Creation Time
  updatedAt: Date;               // Last Update Time
}
```

#### Booking Model
```typescript
interface Booking {
  id: string;                    // Unique Booking ID
  itemId: string;                // Referenced Item ID
  itemTitle: string;             // Item Title (Denormalized)
  itemImage: string;             // Item Primary Image
  renterId: string;              // Renter User ID
  renterName: string;            // Renter Name (Denormalized)
  renterAvatar: string;          // Renter Avatar (Denormalized)
  ownerId: string;               // Owner User ID
  ownerName: string;             // Owner Name (Denormalized)
  ownerAvatar: string;           // Owner Avatar (Denormalized)
  startDate: Date;               // Rental Start Date
  endDate: Date;                 // Rental End Date
  totalPrice: number;            // Total Rental Cost
  agreedPrice: number;           // Agreed Daily Rate
  agreedWeeklyRate: number;      // Agreed Weekly Rate
  agreedMonthlyRate: number;     // Agreed Monthly Rate
  agreedDeposit: number;         // Agreed Deposit Amount
  rentalPeriod: 'day'|'week'|'month'; // Rental Period Type
  status: BookingStatus;         // Booking Status
  paymentStatus: PaymentStatus;  // Payment Status
  createdAt: Date;               // Booking Creation Time
  updatedAt: Date;               // Last Status Update
  agreementUrl?: string;         // Rental Agreement URL (Optional)
}

type BookingStatus = 'pending' | 'confirmed' | 'rejected' | 'active' | 'completed' | 'cancelled';
type PaymentStatus = 'pending' | 'paid' | 'refunded';
```

### 3.3 Data Relationships & Denormalization Strategy

#### Denormalization Decisions
1. **User Information in Bookings**: Store renter/owner names and avatars to avoid joins
2. **Item Information in Bookings**: Store item title and primary image for quick access
3. **Last Message in Conversations**: Store for inbox display without querying messages
4. **Aggregate Ratings**: Store calculated ratings on items and users for performance

#### Data Consistency Strategy
1. **Transactional Updates**: Use Firestore transactions for critical operations
2. **Eventual Consistency**: Accept temporary inconsistency for performance
3. **Background Jobs**: Use Cloud Functions for data synchronization
4. **Client-Side Updates**: Optimistic updates with rollback on failure

## 4. Component Architecture

### 4.1 Component Hierarchy

```
App
├── AuthProvider
│   ├── ThemeProvider
│   │   ├── Header
│   │   │   ├── SearchBar
│   │   │   ├── NotificationBadge
│   │   │   └── UserMenu
│   │   ├── Hero
│   │   ├── CategoryFilter
│   │   ├── ItemGrid
│   │   │   └── ItemCard[]
│   │   ├── ItemDetail
│   │   │   ├── ImageGallery
│   │   │   ├── PricingSection
│   │   │   ├── ReviewList
│   │   │   └── ActionButtons
│   │   ├── UserProfile
│   │   │   ├── ProfileHeader
│   │   │   ├── StatsSection
│   │   │   └── ItemsList
│   │   ├── PostItem
│   │   │   ├── ItemDetailsForm
│   │   │   ├── ImageUpload
│   │   │   └── PricingForm
│   │   ├── InboxPage
│   │   │   ├── ConversationList
│   │   │   └── MessagePane
│   │   └── NotificationsPage
│   │       └── NotificationList
│   └── Modals
│       ├── AuthModal
│       ├── ChatModal
│       ├── ReviewForm
│       ├── ShareLinkModal
│       ├── VerificationModal
│       └── RentalRequestModal
└── Toaster
```

### 4.2 Component Design Patterns

#### Container/Presentational Pattern
```typescript
// Container Component (Logic)
function ItemDetailContainer({ itemId }: { itemId: string }) {
  const [item, setItem] = useState<Item | null>(null);
  const [loading, setLoading] = useState(true);
  
  useEffect(() => {
    itemService.getItemById(itemId).then(setItem);
  }, [itemId]);
  
  return <ItemDetailPresentation item={item} loading={loading} />;
}

// Presentational Component (UI)
function ItemDetailPresentation({ item, loading }: Props) {
  if (loading) return <Skeleton />;
  return <div>{/* UI rendering */}</div>;
}
```

#### Custom Hooks Pattern
```typescript
// Custom Hook for Item Management
function useItems() {
  const [items, setItems] = useState<Item[]>([]);
  const [loading, setLoading] = useState(false);
  
  const loadItems = useCallback(async () => {
    setLoading(true);
    const fetchedItems = await itemService.getAllItems();
    setItems(fetchedItems);
    setLoading(false);
  }, []);
  
  return { items, loading, loadItems };
}
```

#### Context Provider Pattern
```typescript
// Auth Context Provider
const AuthContext = createContext<AuthContextType | null>(null);

export function AuthProvider({ children }: { children: ReactNode }) {
  const [currentUser, setCurrentUser] = useState<User | null>(null);
  const [userProfile, setUserProfile] = useState<UserProfile | null>(null);
  
  useEffect(() => {
    const unsubscribe = onAuthStateChanged(auth, (user) => {
      setCurrentUser(user);
      if (user) {
        userService.getUserById(user.uid).then(setUserProfile);
      }
    });
    return unsubscribe;
  }, []);
  
  return (
    <AuthContext.Provider value={{ currentUser, userProfile }}>
      {children}
    </AuthContext.Provider>
  );
}
```

## 5. Service Layer Architecture

### 5.1 Service Layer Pattern

```typescript
// Base Service Pattern
abstract class BaseService<T, CreateDTO, UpdateDTO> {
  protected repository: BaseRepository<T>;
  
  constructor(repository: BaseRepository<T>) {
    this.repository = repository;
  }
  
  async getById(id: string): Promise<T | null> {
    return this.repository.findById(id);
  }
  
  async create(data: CreateDTO): Promise<T> {
    return this.repository.create(data);
  }
  
  async update(id: string, data: UpdateDTO): Promise<T> {
    return this.repository.update(id, data);
  }
  
  async delete(id: string): Promise<void> {
    return this.repository.delete(id);
  }
}
```

### 5.2 Service Dependencies

```typescript
// Service Dependency Injection
class BookingService {
  private bookingRepository: BookingRepository;
  private notificationRepository: NotificationRepository;
  private itemRepository: ItemRepository;
  
  constructor() {
    this.bookingRepository = new BookingRepository();
    this.notificationRepository = new NotificationRepository();
    this.itemRepository = new ItemRepository();
  }
  
  async createBooking(data: CreateBookingDTO): Promise<Booking> {
    // 1. Create booking
    const booking = await this.bookingRepository.create(data);
    
    // 2. Send notification
    await this.notificationRepository.create({
      userId: data.ownerId,
      type: 'booking_request',
      // ... notification data
    });
    
    // 3. Send email (optional)
    try {
      const { mailService } = await import('./mail.service');
      await mailService.sendBookingNotification(booking);
    } catch (error) {
      console.error('Email sending failed:', error);
    }
    
    return booking;
  }
}
```

### 5.3 Error Handling Strategy

```typescript
// Service Error Handling
class ItemService {
  async getItemById(id: string): Promise<Item> {
    try {
      const item = await this.itemRepository.findById(id);
      if (!item) {
        throw new NotFoundError(`Item with id ${id} not found`);
      }
      return item;
    } catch (error) {
      if (error instanceof NotFoundError) {
        throw error;
      }
      throw new ServiceError(`Failed to fetch item: ${error.message}`);
    }
  }
}

// Custom Error Classes
class ServiceError extends Error {
  constructor(message: string) {
    super(message);
    this.name = 'ServiceError';
  }
}

class NotFoundError extends ServiceError {
  constructor(message: string) {
    super(message);
    this.name = 'NotFoundError';
  }
}
```

## 6. Data Access Layer

### 6.1 Repository Pattern

```typescript
// Base Repository Implementation
class BaseRepository<T> {
  protected collectionName: string;
  protected db: Firestore;
  
  constructor(collectionName: string) {
    this.collectionName = collectionName;
    this.db = db!;
  }
  
  async findById(id: string): Promise<T | null> {
    const doc = await getDoc(doc(this.db, this.collectionName, id));
    return doc.exists() ? this.mapDocumentToEntity(doc) : null;
  }
  
  async create(data: Partial<T>): Promise<T> {
    const docRef = await addDoc(collection(this.db, this.collectionName), {
      ...data,
      createdAt: new Date(),
      updatedAt: new Date(),
    });
    
    const createdDoc = await getDoc(docRef);
    return this.mapDocumentToEntity(createdDoc);
  }
  
  async update(id: string, data: Partial<T>): Promise<T> {
    const docRef = doc(this.db, this.collectionName, id);
    await updateDoc(docRef, {
      ...data,
      updatedAt: new Date(),
    });
    
    const updatedDoc = await getDoc(docRef);
    return this.mapDocumentToEntity(updatedDoc);
  }
  
  async delete(id: string): Promise<void> {
    await deleteDoc(doc(this.db, this.collectionName, id));
  }
  
  protected abstract mapDocumentToEntity(doc: DocumentSnapshot): T;
}
```

### 6.2 Query Optimization

```typescript
// Optimized Query Patterns
class ItemRepository extends BaseRepository<Item> {
  // Index-optimized queries
  async findAvailableItems(): Promise<Item[]> {
    const q = query(
      collection(this.db, 'items'),
      where('available', '==', true),
      orderBy('createdAt', 'desc'),
      limit(50)
    );
    
    const snapshot = await getDocs(q);
    return snapshot.docs.map(doc => this.mapDocumentToEntity(doc));
  }
  
  // Compound index query
  async findItemsByCategory(category: string): Promise<Item[]> {
    const q = query(
      collection(this.db, 'items'),
      where('category', '==', category),
      where('available', '==', true),
      orderBy('rating', 'desc')
    );
    
    const snapshot = await getDocs(q);
    return snapshot.docs.map(doc => this.mapDocumentToEntity(doc));
  }
  
  // Pagination support
  async findItemsPaginated(lastDoc?: DocumentSnapshot, limit = 20): Promise<{
    items: Item[];
    lastDoc: DocumentSnapshot | null;
    hasMore: boolean;
  }> {
    let q = query(
      collection(this.db, 'items'),
      where('available', '==', true),
      orderBy('createdAt', 'desc'),
      limit(limit + 1)
    );
    
    if (lastDoc) {
      q = query(q, startAfter(lastDoc));
    }
    
    const snapshot = await getDocs(q);
    const items = snapshot.docs.slice(0, limit).map(doc => this.mapDocumentToEntity(doc));
    const hasMore = snapshot.docs.length > limit;
    const newLastDoc = hasMore ? snapshot.docs[limit - 1] : null;
    
    return { items, lastDoc: newLastDoc, hasMore };
  }
}
```

## 7. Authentication & Authorization

### 7.1 Authentication Flow

```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant Firebase Auth
    participant Firestore
    
    User->>Frontend: Sign Up/Sign In
    Frontend->>Firebase Auth: createUser/signIn
    Firebase Auth-->>Frontend: User Credentials
    Frontend->>Firestore: Create/Fetch User Profile
    Firestore-->>Frontend: User Profile Data
    Frontend->>Frontend: Update Auth Context
    Frontend-->>User: Authenticated State
```

### 7.2 Authorization Strategy

```typescript
// Security Rules (Firestore)
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Users can read/write their own profile
    match /users/{userId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
    
    // Items are readable by all, writable by owner
    match /items/{itemId} {
      allow read: if true;
      allow create: if request.auth != null;
      allow update, delete: if request.auth != null && 
        request.auth.uid == resource.data.ownerId;
    }
    
    // Bookings are readable by participants, creatable by authenticated users
    match /bookings/{bookingId} {
      allow read: if request.auth != null && 
        (request.auth.uid == resource.data.renterId || 
         request.auth.uid == resource.data.ownerId);
      allow create: if request.auth != null;
      allow update: if request.auth != null && 
        request.auth.uid == resource.data.ownerId;
    }
    
    // Notifications are readable/writable by recipient
    match /notifications/{notificationId} {
      allow read, write: if request.auth != null && 
        request.auth.uid == resource.data.userId;
    }
  }
}
```

### 7.3 Client-Side Authorization

```typescript
// Auth Context with Authorization Checks
export function useAuth() {
  const context = useContext(AuthContext);
  if (!context) {
    throw new Error('useAuth must be used within AuthProvider');
  }
  return context;
}

// Authorization Hook
export function useAuthorization() {
  const { currentUser, userProfile } = useAuth();
  
  const canEditItem = (item: Item): boolean => {
    return currentUser?.uid === item.ownerId;
  };
  
  const canApproveBooking = (booking: Booking): boolean => {
    return currentUser?.uid === booking.ownerId;
  };
  
  const canCreateBooking = (item: Item): boolean => {
    return currentUser?.uid !== item.ownerId && userProfile?.verified === true;
  };
  
  return { canEditItem, canApproveBooking, canCreateBooking };
}
```

## 8. Real-time Features

### 8.1 Real-time Data Synchronization

```typescript
// Real-time Listeners
class MessagingService {
  // Real-time conversation updates
  subscribeToConversations(userId: string, callback: (conversations: Conversation[]) => void) {
    const q = query(
      collection(db!, 'conversations'),
      where('participants', 'array-contains', userId),
      orderBy('lastMessageDate', 'desc')
    );
    
    return onSnapshot(q, (snapshot) => {
      const conversations = snapshot.docs.map(doc => this.mapDocumentToConversation(doc));
      callback(conversations);
    });
  }
  
  // Real-time message updates
  subscribeToMessages(conversationId: string, callback: (messages: Message[]) => void) {
    const q = query(
      collection(db!, 'messages'),
      where('conversationId', '==', conversationId),
      orderBy('createdAt', 'asc')
    );
    
    return onSnapshot(q, (snapshot) => {
      const messages = snapshot.docs.map(doc => this.mapDocumentToMessage(doc));
      callback(messages);
    });
  }
}
```

### 8.2 Notification Polling Strategy

```typescript
// Notification Polling Hook
export function useNotifications() {
  const { currentUser } = useAuth();
  const [unreadCount, setUnreadCount] = useState(0);
  
  useEffect(() => {
    if (!currentUser) return;
    
    const pollNotifications = async () => {
      try {
        const count = await notificationService.getUnreadCount(currentUser.uid);
        setUnreadCount(count);
      } catch (error) {
        console.error('Failed to fetch notification count:', error);
      }
    };
    
    // Initial fetch
    pollNotifications();
    
    // Poll every 30 seconds
    const interval = setInterval(pollNotifications, 30000);
    
    return () => clearInterval(interval);
  }, [currentUser]);
  
  return { unreadCount };
}
```

## 9. File Storage Architecture

### 9.1 Storage Organization

```
Cloud Storage Structure:
/items/{itemId}/
  ├── image_1.jpg
  ├── image_2.jpg
  └── image_3.jpg
/users/{userId}/
  └── avatar/
      └── profile.jpg
/chat/{conversationId}/
  ├── {messageId}_image.jpg
  ├── {messageId}_video.mp4
  └── {messageId}_document.pdf
```

### 9.2 File Upload Strategy

```typescript
// Storage Service Implementation
class StorageService {
  async uploadItemImages(itemId: string, files: File[]): Promise<string[]> {
    const uploadPromises = files.map(async (file, index) => {
      // Compress image before upload
      const compressedFile = await this.compressImage(file);
      
      // Generate unique filename
      const fileName = `image_${index + 1}_${Date.now()}.jpg`;
      const path = `items/${itemId}/${fileName}`;
      
      // Upload to Firebase Storage
      const storageRef = ref(storage!, path);
      const snapshot = await uploadBytes(storageRef, compressedFile);
      
      // Get download URL
      return getDownloadURL(snapshot.ref);
    });
    
    return Promise.all(uploadPromises);
  }
  
  private async compressImage(file: File): Promise<File> {
    return new Promise((resolve) => {
      const canvas = document.createElement('canvas');
      const ctx = canvas.getContext('2d')!;
      const img = new Image();
      
      img.onload = () => {
        // Calculate new dimensions (max 1200px width)
        const maxWidth = 1200;
        const ratio = Math.min(maxWidth / img.width, maxWidth / img.height);
        canvas.width = img.width * ratio;
        canvas.height = img.height * ratio;
        
        // Draw and compress
        ctx.drawImage(img, 0, 0, canvas.width, canvas.height);
        canvas.toBlob((blob) => {
          resolve(new File([blob!], file.name, { type: 'image/jpeg' }));
        }, 'image/jpeg', 0.8);
      };
      
      img.src = URL.createObjectURL(file);
    });
  }
}
```

## 10. Performance Optimization

### 10.1 Frontend Optimization

```typescript
// Code Splitting with React.lazy
const ItemDetail = lazy(() => import('./components/thingrent/ItemDetail'));
const UserProfile = lazy(() => import('./components/thingrent/UserProfile'));
const PostItem = lazy(() => import('./components/thingrent/PostItem'));

// Memoization for Expensive Components
const ItemGrid = memo(({ items, onItemClick }: ItemGridProps) => {
  return (
    <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
      {items.map(item => (
        <ItemCard key={item.id} item={item} onClick={onItemClick} />
      ))}
    </div>
  );
});

// Virtual Scrolling for Large Lists
const VirtualizedItemList = ({ items }: { items: Item[] }) => {
  const [visibleItems, setVisibleItems] = useState<Item[]>([]);
  const [scrollTop, setScrollTop] = useState(0);
  
  const itemHeight = 200;
  const containerHeight = 600;
  const visibleCount = Math.ceil(containerHeight / itemHeight);
  
  useEffect(() => {
    const startIndex = Math.floor(scrollTop / itemHeight);
    const endIndex = Math.min(startIndex + visibleCount, items.length);
    setVisibleItems(items.slice(startIndex, endIndex));
  }, [items, scrollTop]);
  
  return (
    <div 
      style={{ height: containerHeight, overflow: 'auto' }}
      onScroll={(e) => setScrollTop(e.currentTarget.scrollTop)}
    >
      {visibleItems.map(item => (
        <ItemCard key={item.id} item={item} />
      ))}
    </div>
  );
};
```

### 10.2 Database Optimization

```typescript
// Firestore Index Configuration
{
  "indexes": [
    {
      "collectionGroup": "items",
      "queryScope": "COLLECTION",
      "fields": [
        { "fieldPath": "available", "order": "ASCENDING" },
        { "fieldPath": "category", "order": "ASCENDING" },
        { "fieldPath": "rating", "order": "DESCENDING" }
      ]
    },
    {
      "collectionGroup": "bookings",
      "queryScope": "COLLECTION", 
      "fields": [
        { "fieldPath": "renterId", "order": "ASCENDING" },
        { "fieldPath": "status", "order": "ASCENDING" },
        { "fieldPath": "createdAt", "order": "DESCENDING" }
      ]
    },
    {
      "collectionGroup": "notifications",
      "queryScope": "COLLECTION",
      "fields": [
        { "fieldPath": "userId", "order": "ASCENDING" },
        { "fieldPath": "read", "order": "ASCENDING" },
        { "fieldPath": "createdAt", "order": "DESCENDING" }
      ]
    }
  ]
}
```

### 10.3 Caching Strategy

```typescript
// Service Worker for Caching
// sw.js
const CACHE_NAME = 'thingrent-v1';
const urlsToCache = [
  '/',
  '/static/js/bundle.js',
  '/static/css/main.css',
  '/manifest.json'
];

self.addEventListener('install', (event) => {
  event.waitUntil(
    caches.open(CACHE_NAME)
      .then((cache) => cache.addAll(urlsToCache))
  );
});

self.addEventListener('fetch', (event) => {
  event.respondWith(
    caches.match(event.request)
      .then((response) => {
        // Return cached version or fetch from network
        return response || fetch(event.request);
      })
  );
});

// Client-side Caching
class CacheService {
  private cache = new Map<string, { data: any; timestamp: number }>();
  private ttl = 5 * 60 * 1000; // 5 minutes
  
  set(key: string, data: any): void {
    this.cache.set(key, { data, timestamp: Date.now() });
  }
  
  get(key: string): any | null {
    const cached = this.cache.get(key);
    if (!cached) return null;
    
    if (Date.now() - cached.timestamp > this.ttl) {
      this.cache.delete(key);
      return null;
    }
    
    return cached.data;
  }
}
```

## 11. Security Architecture

### 11.1 Input Validation

```typescript
// Validation Schemas
const itemValidationSchema = {
  title: {
    required: true,
    minLength: 3,
    maxLength: 100,
    pattern: /^[a-zA-Z0-9\s\-_]+$/
  },
  description: {
    required: true,
    minLength: 10,
    maxLength: 1000
  },
  pricePerDay: {
    required: true,
    type: 'number',
    min: 1,
    max: 100000
  },
  category: {
    required: true,
    enum: ['Electronics', 'Vehicles', 'Tools', 'Music', 'Sports', 'Books', 'Furniture', 'Photography', 'Gaming', 'Camping', 'Others']
  }
};

// Validation Function
function validateItem(data: any): { isValid: boolean; errors: string[] } {
  const errors: string[] = [];
  
  for (const [field, rules] of Object.entries(itemValidationSchema)) {
    const value = data[field];
    
    if (rules.required && (!value || value.toString().trim() === '')) {
      errors.push(`${field} is required`);
      continue;
    }
    
    if (rules.minLength && value.length < rules.minLength) {
      errors.push(`${field} must be at least ${rules.minLength} characters`);
    }
    
    if (rules.maxLength && value.length > rules.maxLength) {
      errors.push(`${field} must not exceed ${rules.maxLength} characters`);
    }
    
    if (rules.pattern && !rules.pattern.test(value)) {
      errors.push(`${field} contains invalid characters`);
    }
    
    if (rules.type === 'number' && isNaN(Number(value))) {
      errors.push(`${field} must be a valid number`);
    }
    
    if (rules.min && Number(value) < rules.min) {
      errors.push(`${field} must be at least ${rules.min}`);
    }
    
    if (rules.max && Number(value) > rules.max) {
      errors.push(`${field} must not exceed ${rules.max}`);
    }
    
    if (rules.enum && !rules.enum.includes(value)) {
      errors.push(`${field} must be one of: ${rules.enum.join(', ')}`);
    }
  }
  
  return { isValid: errors.length === 0, errors };
}
```

### 11.2 XSS Prevention

```typescript
// Content Sanitization
import DOMPurify from 'dompurify';

function sanitizeUserContent(content: string): string {
  return DOMPurify.sanitize(content, {
    ALLOWED_TAGS: ['b', 'i', 'em', 'strong', 'p', 'br'],
    ALLOWED_ATTR: []
  });
}

// Safe HTML Rendering
function SafeHTML({ content }: { content: string }) {
  const sanitizedContent = sanitizeUserContent(content);
  return <div dangerouslySetInnerHTML={{ __html: sanitizedContent }} />;
}
```

### 11.3 File Upload Security

```typescript
// File Validation
class FileValidator {
  private static readonly ALLOWED_IMAGE_TYPES = ['image/jpeg', 'image/png', 'image/webp'];
  private static readonly MAX_FILE_SIZE = 5 * 1024 * 1024; // 5MB
  
  static validateImageFile(file: File): { isValid: boolean; error?: string } {
    if (!this.ALLOWED_IMAGE_TYPES.includes(file.type)) {
      return { isValid: false, error: 'Only JPEG, PNG, and WebP images are allowed' };
    }
    
    if (file.size > this.MAX_FILE_SIZE) {
      return { isValid: false, error: 'File size must be less than 5MB' };
    }
    
    return { isValid: true };
  }
  
  static async validateImageContent(file: File): Promise<{ isValid: boolean; error?: string }> {
    return new Promise((resolve) => {
      const img = new Image();
      const url = URL.createObjectURL(file);
      
      img.onload = () => {
        URL.revokeObjectURL(url);
        
        if (img.width < 100 || img.height < 100) {
          resolve({ isValid: false, error: 'Image must be at least 100x100 pixels' });
        } else if (img.width > 4000 || img.height > 4000) {
          resolve({ isValid: false, error: 'Image must not exceed 4000x4000 pixels' });
        } else {
          resolve({ isValid: true });
        }
      };
      
      img.onerror = () => {
        URL.revokeObjectURL(url);
        resolve({ isValid: false, error: 'Invalid image file' });
      };
      
      img.src = url;
    });
  }
}
```

## 12. Monitoring & Analytics

### 12.1 Error Tracking

```typescript
// Error Boundary Component
class ErrorBoundary extends Component<
  { children: ReactNode },
  { hasError: boolean; error?: Error }
> {
  constructor(props: { children: ReactNode }) {
    super(props);
    this.state = { hasError: false };
  }
  
  static getDerivedStateFromError(error: Error) {
    return { hasError: true, error };
  }
  
  componentDidCatch(error: Error, errorInfo: ErrorInfo) {
    // Log error to monitoring service
    console.error('Error caught by boundary:', error, errorInfo);
    
    // Send to analytics
    this.logErrorToAnalytics(error, errorInfo);
  }
  
  private logErrorToAnalytics(error: Error, errorInfo: ErrorInfo) {
    // Implementation would send to monitoring service
    const errorData = {
      message: error.message,
      stack: error.stack,
      componentStack: errorInfo.componentStack,
      timestamp: new Date().toISOString(),
      userAgent: navigator.userAgent,
      url: window.location.href
    };
    
    console.log('Error logged:', errorData);
  }
  
  render() {
    if (this.state.hasError) {
      return (
        <div className="error-fallback">
          <h2>Something went wrong</h2>
          <p>We're sorry, but something unexpected happened.</p>
          <button onClick={() => window.location.reload()}>
            Reload Page
          </button>
        </div>
      );
    }
    
    return this.props.children;
  }
}
```

### 12.2 Performance Monitoring

```typescript
// Performance Metrics Collection
class PerformanceMonitor {
  static measurePageLoad() {
    window.addEventListener('load', () => {
      const navigation = performance.getEntriesByType('navigation')[0] as PerformanceNavigationTiming;
      
      const metrics = {
        domContentLoaded: navigation.domContentLoadedEventEnd - navigation.domContentLoadedEventStart,
        loadComplete: navigation.loadEventEnd - navigation.loadEventStart,
        firstPaint: this.getFirstPaint(),
        firstContentfulPaint: this.getFirstContentfulPaint()
      };
      
      this.sendMetrics('page_load', metrics);
    });
  }
  
  static measureUserInteraction(action: string, startTime: number) {
    const duration = performance.now() - startTime;
    this.sendMetrics('user_interaction', { action, duration });
  }
  
  private static getFirstPaint(): number {
    const paintEntries = performance.getEntriesByType('paint');
    const firstPaint = paintEntries.find(entry => entry.name === 'first-paint');
    return firstPaint ? firstPaint.startTime : 0;
  }
  
  private static getFirstContentfulPaint(): number {
    const paintEntries = performance.getEntriesByType('paint');
    const fcp = paintEntries.find(entry => entry.name === 'first-contentful-paint');
    return fcp ? fcp.startTime : 0;
  }
  
  private static sendMetrics(type: string, data: any) {
    // Send to analytics service
    console.log(`Performance metric [${type}]:`, data);
  }
}
```

## 13. Deployment Architecture

### 13.1 Build Configuration

```typescript
// vite.config.ts
export default defineConfig({
  root: './frontend',
  envDir: '..',
  build: {
    outDir: '../dist',
    sourcemap: true,
    rollupOptions: {
      output: {
        manualChunks: {
          vendor: ['react', 'react-dom'],
          firebase: ['firebase/app', 'firebase/auth', 'firebase/firestore'],
          ui: ['@radix-ui/react-dialog', '@radix-ui/react-dropdown-menu']
        }
      }
    }
  },
  plugins: [react(), tailwindcss()],
  resolve: {
    alias: {
      '@': path.resolve(__dirname, './frontend/src'),
      '@shared': path.resolve(__dirname, './shared'),
      '@backend': path.resolve(__dirname, './backend/src')
    }
  }
});
```

### 13.2 Environment Configuration

```bash
# Production Environment Variables
VITE_FIREBASE_API_KEY=production_api_key
VITE_FIREBASE_AUTH_DOMAIN=thingrent-prod.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=thingrent-prod
VITE_FIREBASE_STORAGE_BUCKET=thingrent-prod.appspot.com
VITE_FIREBASE_MESSAGING_SENDER_ID=123456789
VITE_FIREBASE_APP_ID=1:123456789:web:abcdef

# Development Environment Variables
VITE_FIREBASE_API_KEY=development_api_key
VITE_FIREBASE_AUTH_DOMAIN=thingrent-dev.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=thingrent-dev
VITE_FIREBASE_STORAGE_BUCKET=thingrent-dev.appspot.com
VITE_FIREBASE_MESSAGING_SENDER_ID=987654321
VITE_FIREBASE_APP_ID=1:987654321:web:fedcba
```

### 13.3 CI/CD Pipeline

```yaml
# .github/workflows/deploy.yml
name: Deploy to Firebase

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Setup Node.js
      uses: actions/setup-node@v3
      with:
        node-version: '18'
        cache: 'npm'
    
    - name: Install dependencies
      run: npm ci
    
    - name: Run tests
      run: npm run test
    
    - name: Build application
      run: npm run build
      env:
        VITE_FIREBASE_API_KEY: ${{ secrets.FIREBASE_API_KEY }}
        VITE_FIREBASE_AUTH_DOMAIN: ${{ secrets.FIREBASE_AUTH_DOMAIN }}
        VITE_FIREBASE_PROJECT_ID: ${{ secrets.FIREBASE_PROJECT_ID }}
        VITE_FIREBASE_STORAGE_BUCKET: ${{ secrets.FIREBASE_STORAGE_BUCKET }}
        VITE_FIREBASE_MESSAGING_SENDER_ID: ${{ secrets.FIREBASE_MESSAGING_SENDER_ID }}
        VITE_FIREBASE_APP_ID: ${{ secrets.FIREBASE_APP_ID }}
    
    - name: Deploy to Firebase
      uses: FirebaseExtended/action-hosting-deploy@v0
      with:
        repoToken: '${{ secrets.GITHUB_TOKEN }}'
        firebaseServiceAccount: '${{ secrets.FIREBASE_SERVICE_ACCOUNT }}'
        projectId: thingrent-prod
```

This comprehensive design document covers all aspects of the ThingRent application architecture, from high-level system design to detailed implementation patterns. The architecture is designed to be scalable, maintainable, and secure while providing excellent user experience.
# Ionic Vue + Firebase Mobile Web App Roadmap

## Goal

Build a mobile-first, installable web app with Ionic Vue that uses Firebase for authentication, database, storage, and optional serverless functions. This roadmap assumes a general MVP and should be adjusted when concrete screens and entities are known.

## Architecture

```text
Ionic Vue UI
  -> Vue composables and Pinia stores
  -> Firebase Web SDK
  -> Firebase Authentication
  -> Cloud Firestore
  -> Firebase Storage
  -> Firebase Hosting / Cloud Functions (optional)

External browser APIs:
  - Capacitor plugins for camera, geolocation, notifications, and device storage
```

Ionic provides the mobile UI components and navigation. Vue owns the application state and reactive UI. Firebase owns hosted backend services. The browser or Capacitor runtime communicates directly with Firebase for the MVP, subject to Firebase Security Rules.

## 1. Product and Design Foundation

**Deliverables**

- Define the app audience and primary user journey.
- Define MVP screens and out-of-scope features.
- Create low-fidelity navigation and wireframes.
- Choose a consistent Ionic theme and design tokens.
- Define the Firebase data model and sample entities.

**Recommended MVP structure**

```text
Landing/sign-in
  -> Main tabs
     -> Home
     -> Primary feature
     -> Profile
  -> Create/edit flow
  -> Detail view
  -> Settings
```

**Acceptance criteria**

- Every MVP screen is represented in a navigation flow.
- Core user journeys do not require more than three steps.
- Firebase entities and relationships are documented.

## 2. Local and Firebase Setup

**Create the project**

```bash
npm create ionic-vue@latest my-app -- --type=vue
cd my-app
npm install
npm install firebase pinia
```

**Create a Firebase project**

1. Open the Firebase console and create a project.
2. Register a Web app.
3. Enable Authentication providers you need.
4. Create a Firestore database.
5. Enable Storage if the app uploads files.
6. Enable Hosting if the app will be publicly deployed.

**Configure environment variables**

Create `.env.local`:

```dotenv
VITE_FIREBASE_API_KEY=...
VITE_FIREBASE_AUTH_DOMAIN=...
VITE_FIREBASE_PROJECT_ID=...
VITE_FIREBASE_STORAGE_BUCKET=...
VITE_FIREBASE_MESSAGING_SENDER_ID=...
VITE_FIREBASE_APP_ID=...
VITE_FIREBASE_MEASUREMENT_ID=...
```

Never commit `.env.local` or service account keys. Firebase web configuration is not an API secret, but project identifiers and production settings should still be environment-specific.

**Initialize Firebase SDK**

Create `src/firebase.ts`:

```ts
import { initializeApp } from "firebase/app";
import { getAuth } from "firebase/auth";
import { getFirestore } from "firebase/firestore";
import { getStorage } from "firebase/storage";

const app = initializeApp({
  apiKey: import.meta.env.VITE_FIREBASE_API_KEY,
  authDomain: import.meta.env.VITE_FIREBASE_AUTH_DOMAIN,
  projectId: import.meta.env.VITE_FIREBASE_PROJECT_ID,
  storageBucket: import.meta.env.VITE_FIREBASE_STORAGE_BUCKET,
  messagingSenderId: import.meta.env.VITE_FIREBASE_MESSAGING_SENDER_ID,
  appId: import.meta.env.VITE_FIREBASE_APP_ID,
  measurementId: import.meta.env.VITE_FIREBASE_MEASUREMENT_ID,
});

export const auth = getAuth(app);
export const db = getFirestore(app);
export const storage = getStorage(app);
```

## 3. Authentication

Add an Auth composable or Pinia store to centralize sign-in state.

```ts
import { auth } from "@/firebase";
import {
  onAuthStateChanged,
  signInWithEmailAndPassword,
  createUserWithEmailAndPassword,
  signOut,
  type User,
} from "firebase/auth";

export function subscribeToAuth(callback: (user: User | null) => void) {
  return onAuthStateChanged(auth, callback);
}

export const signIn = (email: string, password: string) =>
  signInWithEmailAndPassword(auth, email, password);

export const signUp = (email: string, password: string) =>
  createUserWithEmailAndPassword(auth, email, password);

export const signOutUser = () => signOut(auth);
```

Protect authenticated routes in `App.vue` or the router guard. Do not rely only on route hiding; enforce access with Firebase Security Rules.

Recommended authentication order:

1. Email/password
2. Password reset and email verification
3. Google, Apple, or phone authentication when required
4. Account deletion and sign-out flows

## 4. Firestore Data Model

Prefer simple, denormalized collections for the MVP.

```text
users/{uid}
  displayName
  photoURL
  createdAt

items/{itemId}
  ownerUid
  title
  description
  status
  createdAt
  updatedAt

items/{itemId}/comments/{commentId}
  authorUid
  text
  createdAt
```

Use the authenticated user ID as the owner ID. For personal data, scope collections or documents under `users/{uid}`. Store timestamps with `serverTimestamp()` and model one-to-many relationships with subcollections or indexed owner IDs.

Example write:

```ts
import { addDoc, collection, serverTimestamp } from "firebase/firestore";
import { auth, db } from "@/firebase";

export async function createItem(title: string, description: string) {
  const uid = auth.currentUser?.uid;
  if (!uid) throw new Error("User is not signed in");

  return addDoc(collection(db, "items"), {
    ownerUid: uid,
    title,
    description,
    status: "active",
    createdAt: serverTimestamp(),
    updatedAt: serverTimestamp(),
  });
}
```

Example real-time subscription:

```ts
import { collection, onSnapshot, query, where } from "firebase/firestore";

export function watchMyItems(uid: string, callback: (items: unknown[]) => void) {
  const q = query(collection(db, "items"), where("ownerUid", "==", uid));

  return onSnapshot(q, (snapshot) => {
    callback(snapshot.docs.map((doc) => ({ id: doc.id, ...doc.data() })));
  });
}
```

## 5. Security Rules

Start restrictive and expand only for documented operations.

```text
rules_version = '2';

service cloud.firestore {
  match /databases/{database}/documents {
    function signedIn() {
      return request.auth != null;
    }

    function isOwner(uid) {
      return signedIn() && request.auth.uid == uid;
    }

    match /users/{uid} {
      allow read, write: if isOwner(uid);
    }

    match /items/{itemId} {
      allow create: if signedIn()
        && request.resource.data.ownerUid == request.auth.uid;
      allow read: if signedIn();
      allow update, delete: if signedIn()
        && resource.data.ownerUid == request.auth.uid;
    }
  }
}
```

Use the Firebase Emulator Suite before deploying rules. Test both authorized and unauthorized reads and writes.

## 6. Storage

For uploads:

```ts
import { ref, uploadBytes, getDownloadURL } from "firebase/storage";
import { storage, auth } from "@/firebase";

export async function uploadProfileImage(file: File) {
  const uid = auth.currentUser?.uid;
  if (!uid) throw new Error("User is not signed in");

  const fileRef = ref(storage, `users/${uid}/profile.jpg`);
  await uploadBytes(fileRef, file);
  return getDownloadURL(fileRef);
}
```

Example Storage rule:

```text
rules_version = '2';

service firebase.storage {
  match /b/{bucket}/o {
    match /users/{uid}/{fileName} {
      allow read: if request.auth != null;
      allow write: if request.auth != null
        && request.auth.uid == uid
        && request.resource.size < 5 * 1024 * 1024
        && request.resource.contentType.matches('image/.*');
    }
  }
}
```

## 7. Recommended Project Structure

```text
src/
  assets/
  components/
  composables/
    useAuth.ts
    useItems.ts
  firebase.ts
  router/
    index.ts
  stores/
    authStore.ts
  theme/
    variables.css
  types/
  views/
  App.vue
  main.ts
firebase.json
firestore.rules
storage.rules
.env.local
```

Use composables for Firebase subscriptions and lifecycle cleanup. Use Pinia for shared state, such as the current user and app preferences. Keep views responsible for UI orchestration, not Firebase query details.

## 8. Ionic Mobile UX

Use Ionic components consistently:

- `IonTabs` for primary navigation
- `IonPage` and `IonHeader` for standard screens
- `IonRouterOutlet` and `ionViewDidEnter` for navigation lifecycle
- `IonRefresher` for pull-to-refresh
- `IonInfiniteScroll` for pagination
- `IonModal` and `IonActionSheet` for secondary flows
- `IonToast` and `IonAlert` for feedback
- `IonSkeletonText` for loading states
- `IonLoading` for blocking operations

Add safe-area-aware styles:

```css
ion-content {
  --padding-top: env(safe-area-inset-top);
  --padding-bottom: env(safe-area-inset-bottom);
}
```

## 9. Offline and Reliability

For Firestore:

- Use real-time listeners for frequently changing views.
- Use one-time `getDoc`/`getDocs` reads for less dynamic data.
- Test offline behavior and reconnect state.
- Explicitly handle listener errors and write failures.
- Queue only the operations that cannot be lost.

Firebase Web SDK cache behavior can improve offline UX, but offline support must be verified in the target browsers and Capacitor platforms. Do not promise local-first behavior before testing it.

## 10. Capacitor

Add native capabilities when the browser is insufficient:

```bash
npm install @capacitor/core @capacitor/cli
npx cap init
npx cap add android
npx cap add ios
npm run build
npx cap sync
npx cap open android
npx cap open ios
```

Capacitor native projects should come after the PWA and browser behavior are stable. Firebase usually remains the same web SDK, while device-only features use Capacitor plugins.

## 11. Testing Plan

**Minimum automated coverage**

- Auth store: sign-in, sign-out, session restoration
- Router guards: anonymous and authenticated access
- Firestore composable: successful and failed reads
- Create/update/delete item flows
- Security Rules: owner and non-owner access
- Storage rules: file type and size limits
- Responsive layout: phone, tablet, and desktop widths

**Commands**

```bash
npm run test:unit
npm run lint
npm run build
firebase emulators:start
firebase deploy
```

## 12. Deployment

**Firebase Hosting**

```bash
npm install -g firebase-tools
firebase login
firebase init
npm run build
firebase deploy --only hosting,firestore:rules,storage
```

Configure the Ionic/Vite output directory as `dist` and add an SPA rewrite so client-side routes work:

```json
{
  "hosting": {
    "public": "dist",
    "ignore": ["firebase.json", "**/.*", "**/node_modules/**"],
    "rewrites": [{ "source": "**", "destination": "/index.html" }]
  }
}
```

For production:

- Use environment-specific Firebase projects.
- Configure allowed domains and OAuth redirect URLs.
- Set budget alerts and usage monitoring.
- Enable App Check for abuse resistance where supported.
- Add analytics and crash reporting only after consent requirements are understood.

## 13. Delivery Phases

### Phase 1: Foundation

- Scaffold Ionic Vue
- Configure routing, theme, and state management
- Initialize Firebase
- Establish emulator and environment configuration

### Phase 2: Authentication and Profile

- Implement sign-up, sign-in, password reset, and sign-out
- Add auth persistence and route protection
- Create the user profile document
- Implement account deletion

### Phase 3: Core MVP Feature

- Implement the primary collection and detail screens
- Add create, read, update, and delete flows
- Add real-time updates and loading/error states
- Add pagination and validation

### Phase 4: Supporting Features

- Add Storage uploads
- Add search or filtering
- Add push notifications if needed
- Add offline recovery and reconnect UX

### Phase 5: Hardening

- Write and test Security Rules
- Run accessibility checks
- Run unit and end-to-end tests
- Test on actual iOS and Android devices
- Complete privacy and account-deletion flows

### Phase 6: Launch

- Deploy to Firebase Hosting
- Configure a custom domain
- Verify monitoring and usage alerts
- Deploy native builds if using Capacitor
- Document release and rollback procedures

## Definition of Done

A feature is complete when:

- It works from Ionic mobile navigation.
- Authentication and ownership are enforced in Firebase Rules.
- Loading, empty, error, and offline states are handled.
- Data validation is performed on the client and, where required, on the backend.
- Unit or integration coverage exists for the core behavior.
- It passes phone-sized layout checks and device testing.
- Production configuration contains no development secrets or emulator routing.

## Suggested Backlog Order

1. Create project and theme foundation
2. Configure Firebase and emulator
3. Add authentication
4. Add route protection
5. Create the core Firestore entity
6. Build create/list/detail/update flows
7. Add profile and Storage
8. Add offline/error states
9. Add Security Rules tests
10. Add PWA or Capacitor packaging
11. Add end-to-end tests
12. Deploy and monitor

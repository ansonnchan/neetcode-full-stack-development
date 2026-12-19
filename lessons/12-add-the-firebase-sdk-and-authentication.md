# Lesson 12: Add the Firebase SDK and Authentication

## Overview

This lesson introduces Firebase Authentication and integrates Google sign-in into the application.

A Firebase authentication utility is created to handle signing users in, signing them out, and listening for changes to their authentication state. This provides the foundation for identifying users and supporting authenticated features throughout the application.

## Key Concepts

- **Firebase Authentication:** A Firebase service that handles user authentication without requiring us to build our own authentication system.
- **Authentication Providers:** Firebase supports multiple sign-in providers, including Google, GitHub, and Facebook.
- **Google Popup Authentication:** `signInWithPopup()` opens a popup window that allows users to authenticate with their Google account.
- **Authentication State Listener:** `onAuthStateChanged()` listens for changes to the user's authentication state, such as signing in, signing out, or restoring an existing session.
- **Firebase User Object:** Represents an authenticated user and contains information such as their unique UID, email, and display name. The callback receives `null` when no user is signed in.
- **Unsubscribe Function:** The authentication state listener returns a function that stops listening for future authentication changes.

## Architecture & Workflow

Firebase Authentication acts as the authentication provider for the frontend.

```text
Frontend Application
        |
        v
Firebase Authentication Utility
        |
        +--------------------------+
        |            |             |
        v            v             v
 Google Sign-in  Sign Out   Auth State Listener
        |            |             |
        v            v             v
       Firebase Authentication
                  |
                  v
         User Object or null
                  |
                  v
         Frontend Updates UI
```

The utility centralizes authentication logic so different parts of the frontend can use the same functions instead of interacting with Firebase directly.

## Implementation

1. **Initialize Firebase**
   - Import the required Firebase SDK functions.
   - Create a Firebase configuration object using the project's credentials.
   - Initialize the Firebase application:

     ```ts
     import { initializeApp } from 'firebase/app';

     const app = initializeApp(firebaseConfig);
     ```

2. **Initialize Firebase services**
   - Initialize Firebase Analytics with `getAnalytics()`.
   - Initialize Firebase Authentication with `getAuth()`.

     ```ts
     import { getAnalytics } from 'firebase/analytics';
     import { getAuth } from 'firebase/auth';

     const analytics = getAnalytics(app);
     const auth = getAuth(app);
     ```

3. **Implement Google sign-in**
   - Create a `GoogleAuthProvider` instance.
   - Call `signInWithPopup()` to authenticate the user through a Google popup.
   - Return the resulting promise, which resolves with the user's authentication credentials.

     ```ts
     import { GoogleAuthProvider, signInWithPopup } from 'firebase/auth';

     export function signInWithGoogle() {
       // Firebase also supports other providers (e.g., GitHubAuthProvider, FacebookAuthProvider).
       return signInWithPopup(auth, new GoogleAuthProvider());
     }
     ```

4. **Implement sign-out**
   - Call `auth.signOut()` to sign the current user out.
   - Return the promise so callers can handle its completion or failure.

     ```ts
     export function signOut() {
       return auth.signOut();
     }
     ```

5. **Listen for authentication state changes**
   - Use `onAuthStateChanged()` to register a callback.
   - The callback receives a `User` object when authenticated, or `null` when signed out.
   - Return the unsubscribe function so components can stop listening when necessary.

     ```ts
     import { onAuthStateChanged, type User } from 'firebase/auth';
     
     export function onAuthStateChangedListener(callback: (user: User | null) => void) {
       return onAuthStateChanged(auth, callback);
     }
     ```

## Important Details

- **Dependencies:**
  - `firebase/app` — initializes the Firebase application.
  - `firebase/analytics` — provides Firebase Analytics.
  - `firebase/auth` — provides authentication functionality.
- **Firebase initialization:**
  - `initializeApp(firebaseConfig)` initializes the Firebase application.
  - `getAuth(app)` retrieves the Authentication instance.
  - `getAnalytics(app)` initializes Analytics.
- **Authentication functions:**

| Function | Purpose |
| :--- | :--- |
| `signInWithGoogle()` | Opens a Google sign-in popup. |
| `signOut()` | Signs the current user out. |
| `onAuthStateChangedListener(callback)` | Listens for authentication state changes. |

- **Promises:** Sign-in and sign-out operations are asynchronous. Returning their promises allows the calling component to use `.then()`, `.catch()`, or `async/await`.
- **Authentication state:** The authentication listener helps determine the current user, including when Firebase restores an existing session.
- **Unsubscribing:** Components should unsubscribe from authentication listeners when they no longer need them to avoid unnecessary listeners.
- **Firebase configuration:** The client-side configuration identifies the Firebase project. The API key is not a substitute for authorization. Firebase Security Rules should protect access to Firebase resources.

## Key Takeaways

- Firebase Authentication provides ready-made authentication functionality without requiring a custom authentication backend.
- Authentication providers allow users to sign in through services such as Google.
- `signInWithPopup()` handles the Google sign-in flow and returns a promise.
- `onAuthStateChanged()` provides a reliable way to react to authentication changes and restore the UI based on the current user.
- Centralizing authentication logic in a utility makes it reusable across frontend components.

## Related Concepts

- **OAuth 2.0:** An authorization framework underlying many third-party sign-in integrations.
- **React State:** Authentication state can be stored in React state so components can react to changes.
- **React Context:** Can provide the authenticated user throughout the application without passing user information through multiple components.
- **Firebase Security Rules:** Control access to Firebase resources based on authentication and other conditions.
- **Session Persistence:** Firebase can maintain authentication state across page reloads, depending on its configured persistence mechanism.
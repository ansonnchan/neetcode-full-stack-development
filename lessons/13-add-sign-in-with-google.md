# Lesson 13: Sign-In and Sign-Out UI with Auth State

## Overview

This lesson builds functional Sign In and Sign Out buttons using the Firebase authentication utilities from Lesson 12, then wires them into a client-side `Navbar` that conditionally renders UI based on live authentication state.


## Key Concepts

- **Next.js Client Components (`"use client"`):** Components in Next.js App Router default to Server Components. Adding `"use client"` at the top of a file enables browser interactivity such as `onClick` handlers and React hooks.
- **Closures:** The cleanup function returned from `useEffect` closes over the `unsubscribe` reference created inside the effect so React can tear down the listener later.
- **`useState`:** Stores the current `User | null` state so components re-render when authentication changes.
- **`useEffect`:** Registers the `onAuthStateChangedListener` subscription and returns a cleanup function to unsubscribe when the component unmounts.
- **Conditional Auth UI:** Renders sign-in or sign-out controls depending on whether `user` is authenticated (`User`) or signed out (`null`).

## Architecture & Workflow

```text
Navbar (Client Component)
   |
   +--> useState(user)
   +--> useEffect() --> onAuthStateChangedListener() --> unsubscribe() on cleanup
   |
   +--> SignIn / Sign Out Buttons (onClick)
              |
              v
   firebase.ts (signInWithGoogle, signOut)
              |
              v
        Firebase Auth --> User | null --> Re-renders Navbar
```

## Implementation

1. **Create the Sign-In / Sign-Out button component**
   - Mark the file as a Client Component so `onClick` handlers can execute in the browser.
   - Connect the buttons to `signInWithGoogle` and `signOut` from `../firebase/firebase`.

   ```tsx
   "use client";

   import { Fragment } from "react";
   import styles from "./sign-in.module.css";
   import { signInWithGoogle, signOut } from "../firebase/firebase";

   export default function SignIn() {
     return (
       <Fragment>
         <button className={styles.signin} onClick={signInWithGoogle}>
           Sign In
         </button>
         <button className={styles.signin} onClick={signOut}>
           Sign Out
         </button>
       </Fragment>
     );
   }
   ```

2. **Subscribe to auth state in `Navbar`**
   - Hold the current user in state (`User | null`).
   - Register `onAuthStateChangedListener` inside `useEffect` and return a cleanup function that calls `unsubscribe()`.
   - Note: pass a dependency array (such as `[]`) so the listener is not re-created unnecessarily on every render.

   ```tsx
   "use client";

   import { useEffect, useState } from "react";
   import type { User } from "firebase/auth";
   import { onAuthStateChangedListener } from "../firebase/firebase";

   export default function Navbar() {
     const [user, setUser] = useState<User null |>(null);

     useEffect(() => {
       const unsubscribe = onAuthStateChangedListener((user) => {
         setUser(user);
       });

       return () => unsubscribe();
     }, []);

     return (
       <nav>
         {user ? <span>{user.email}</span> : <span>Signed out</span>}
       </nav>
     );
   }
   ```


This is what we have now. Clicking Sign-in will create a Google Auth popup. 

   ![sign in](../assets/lesson-13-sign-in.png)

If a user is signed in, a Sign-out button will appear instead like below.

![sign out](../assets/lesson-13-sign-out.png)

We can tell our authentication works because in Firebase Console, we can actually see our users. In this case, I just signed in and there was no delay between the syncing. This is another good reason for using Firebase services because it's well maintained, scalable and reliable.

![users](../assets/lesson-13-users.png)
## Important Details

- **Why `"use client"` matters:** Passing `onClick` handlers or using `useState`/`useEffect` in a Server Component causes a Next.js build/runtime error because event listeners and hooks require client-side JavaScript.
- **Effect dependencies:** In the snippet from your notes, `useEffect` was missing `[]`, which can cause it to run on every render instead of once on mount.
- **Styling:** Button styles are scoped via CSS Modules (`./sign-in.module.css`).

## Key Takeaways

- Event handlers (`onClick`) and auth hooks require Client Components in Next.js.
- `onAuthStateChangedListener` + `useEffect` keeps React state synced with Firebase sessions.
- Returning `() => unsubscribe()` relies on closure capture to prevent duplicate listeners and memory leaks.

## Related Concepts

- **React Context:** Useful if multiple components need `user` without prop drilling from `Navbar`.
- **Conditional Rendering:** Toggling between Sign In and Sign Out / profile views based on `user`.


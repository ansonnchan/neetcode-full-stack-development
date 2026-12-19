# 15. Add the Create User Function

## Overview

This lesson adds a Firebase Cloud Function (`createUser`) that automatically creates a user profile document in Cloud Firestore whenever a new Firebase Authentication user is created. Backend/API functions for the project are organized in a dedicated `yt-api-service` folder.

## Key Concepts

- **Serverless Cloud Functions:** Event-driven, stateless functions (similar to AWS Lambda) backed by managed containers that scale up and down automatically.
- **Auth Trigger (`onCreate`):** Fires asynchronously after Firebase Authentication creates a new user account, receiving the `UserRecord` payload.
- **Firebase Admin SDK:** Server-side SDK (`firebase-admin/app`, `firebase-admin/firestore`) used inside trusted backends to bypass client-side security rules and write database records.
- **Cloud Firestore (NoSQL):** A document-oriented NoSQL database—not a relational SQL table.
  - **Collection:** A container of documents (closer to a *folder* or *namespace* than a SQL column).
  - **Document:** A JSON-like record keyed by ID (closer to a *row/record* than a column).
  - **`.set(data)`:** Creates the document if it does not exist, or overwrites it if it already exists.

## Architecture & Workflow

```text
Firebase Authentication (New User Created)
        |
        v  auth.user().onCreate
yt-api-service (Cloud Function: createUser)
        |
        +--> Extract { uid, email, photoURL }
        +--> Firestore: users/{uid}.set(userInfo)
        +--> Log creation via logger.info()
```

## Implementation

1. **Organize backend functions**
   - Keep CRUD and background functions isolated in `yt-api-service`.

2. **Initialize Admin SDK and Firestore**
   - Call `initializeApp()` once per function instance and instantiate `new Firestore()`.

3. **Define the `createUser` trigger**
   - Extract `uid`, `email`, and `photoURL` from the auth event user.
   - Write the profile to `users/{user.uid}` and log the result.

   ```ts
   import * as logger from "firebase-functions/logger";
   import * as functions from "firebase-functions/v1";
   import { initializeApp } from "firebase-admin/app";
   import { Firestore } from "firebase-admin/firestore";

   initializeApp();
   const db = new Firestore();

   export const createUser = functions.auth.user().onCreate(async (user) => {
     const userInfo = {
       uid: user.uid,
       email: user.email,
       photoURL: user.photoURL,
     };

     await db.collection("users").doc(user.uid).set(userInfo);

     logger.info(`User created: ${JSON.stringify(userInfo)}`);
   });
   ```

   You don't know this but IT WAS SO ANNOYING trying to conform to Google's super strict linter. But whatever, looks pretty.

## Important Details

-  Firebase/Firestore is NoSQL under the hood. A **collection** is a group of documents (not a SQL column), and a **document** is the record (analogous to a row/object).
- **SDK generation note:** The snippet uses `firebase-functions/v1` (`functions.auth.user().onCreate`), which is still supported for v1 triggers; newer Firebase Functions projects also have v2 equivalents where applicable.
- **Idempotency / overwrites:** `doc(user.uid).set(userInfo)` creates the document if missing, or overwrites existing fields if re-triggered.
- **Screenshots:** Omitted due to confidentiality.

## Key Takeaways

- Auth `onCreate` triggers decouple profile provisioning from frontend sign-in flows.
- Firestore is NoSQL: collections hold documents, and `.set()` upserts at `users/{uid}`.
- Keeping functions in `yt-api-service` separates backend logic from the frontend app.

## Related Concepts

- **Idempotency & Retries:** Background triggers can retry on transient failures, so profile writes should stay safe to replay.
- **Firestore Security Rules:** Protect `users/{uid}` reads/writes on the client side even though Admin SDK writes bypass them.


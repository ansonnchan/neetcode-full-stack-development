# 16. Add the Upload Video Function

## Overview

This lesson implements a callable Firebase Cloud Function (`generateUploadUrl`) that authenticates the caller and returns a short-lived, v4 signed Cloud Storage URL so the client can upload a raw video directly to the raw-video bucket without routing large media files through the backend.

## Key Concepts

- **Callable Cloud Function (`onCall`):** An HTTPS function invoked directly from Firebase client SDKs with automatic auth context (`request.auth`) and structured payload/error handling.
- **`HttpsError` (`unauthenticated`):** Standard error type thrown when a request lacks valid authentication context.
- **Signed URLs (v4, `action: "write"`):** Temporary credentials granting a client permission to upload a single object directly to Cloud Storage for a bounded expiration window (15 minutes here).
- **Concurrency Cap (`maxInstances: 1`):** Limits scaling of the callable function instance count for cost/quota control during development or low-traffic phases.

## Architecture & Workflow

```text
Client App
  |
  +--> 1. onCall("generateUploadUrl", { fileExtension })
  |          |
  |          v
  |     Cloud Function: generateUploadUrl
  |       - Verify request.auth (else HttpsError "unauthenticated")
  |       - Build filename: <uid>-<Date.now()>.<fileExtension>
  |       - bucket.file(filename).getSignedUrl({ version: "v4", action: "write", expires: +15m })
  |       - Return { url, filename }
  |
  +--> 2. HTTP PUT/upload directly to Cloud Storage (rawVideoBucketName/filename)
```

## Implementation

1. **Enforce authentication**
   - Reject unauthenticated callers early with `HttpsError("unauthenticated", ...)`.

2. **Build a user-scoped filename**
   - Read `auth.uid` and `request.data.fileExtension` to form `${auth.uid}-${Date.now()}.${data.fileExtension}`.  

3. **Generate and return the signed URL** 
  - Request a v4 `write` signed URL expiring in 15 minutes from `rawVideoBucketName`, returning `{ url, filename }`.  
  
  ```ts 
  export const generateUploadUrl = onCall({ maxInstances: 1 }, async (request) => { 
    
    // Check authentication before accessing the caller's UID. 
    
    if (!request.auth) { 
      throw new HttpsError( "unauthenticated", "The function must be called while authenticated.", 

      ); }  
    
    const auth = request.auth; 
    const data = request.data; 
    const bucket = storage.bucket(rawVideoBucketName);  
    
    // The client provides the file extension in the callable request data. // Timestamp-based names are unlikely to collide for a given user. 
    const filename = `${auth.uid}-${Date.now()}.${data.fileExtension}`;

     // Generate a v4 signed URL for this specific file.
     const [url] = await bucket.file(filename).getSignedUrl({
       version: "v4",
       action: "write",
       expires: Date.now() + 15 * 60 * 1000, // 15 minutes
     });

     return { url, filename };
   });
   ```

## Important Details

- **Bucket target:** Uses `rawVideoBucketName` (separate from any transcoded/processed output bucket).
- **Expiration window:** `Date.now() + 15 * 60 * 1000` (15 minutes) limits exposure if a signed URL is leaked.
- **Input validation note:** `data.fileExtension` is currently trusted directly; in production you should validate/allowlist extensions and enforce content-type/size constraints.
- **Instance cap:** `maxInstances: 1` can bottleneck bursts; raise it once load/quota requirements are verified.

## Key Takeaways

- Direct-to-bucket uploads via signed URLs keep video bandwidth off Cloud Functions.
- Checking `request.auth` first prevents anonymous bucket writes.
- Returning `filename` alongside `url` lets the client track or reference the uploaded object afterward.

## Related Concepts

- **Direct-to-Storage Uploads / CORS:** Browser uploads to signed URLs require matching CORS rules on the target Cloud Storage bucket.
- **Event-Driven Transcoding Pipelines:** Object finalization in `rawVideoBucketName` typically triggers downstream processing (e.g., Pub/Sub, Cloud Run, or Storage triggers).


# 18. Add Videos to Firestore

## Overview

This lesson addresses duplicate video processing in the transcoding pipeline by storing video metadata and processing status in Cloud Firestore. If Cloud Run fails to acknowledge a Pub/Sub delivery with a `200` status code, Pub/Sub retries (every 600 seconds in this setup), which can cause duplicate transcoding and repeated Cloud Storage writes. Tracking status in Firestore (`processing`, `processed`/`completed`) provides a practical idempotency guard and lets the UI know when a video is ready to serve.

## Key Concepts

- **At-Least-Once Delivery & Retries (Pub/Sub):** If Cloud Run does not return a `200` acknowledgment, Pub/Sub redelivers the message, leading to duplicate work if the handler is not guarded.
- **Idempotency:** Designing operations so repeating them produces the same state without duplicate side effects—here, checking/recording video status in Firestore before transcoding.
- **Firestore Metadata Helpers:** Reading, upserting (with `{ merge: true }`), and checking whether a `videoId` already exists in the `videoCollectionId` collection.
- **Status Lifecycle:** Transitioning metadata from `processing` while transcoding to a terminal state like `processed` or `completed` once finished.

## Architecture & Workflow

```text
Cloud Storage (Raw Video) --> Pub/Sub Push --> Cloud Run Worker
                                                  |
                                                  +--> getVideo / isVideoNew(videoId)
                                                  |         |
                                                  |         +--> Already processing/done? Skip & ACK (200)
                                                  |
                                                  +--> setVideo(videoId, { status: "processing", ... })
                                                  +--> Transcode & write to Processed Bucket
                                                  +--> setVideo(videoId, { status: "processed", ... })
                                                  +--> Return HTTP 200 ACK
```

## Implementation

1. **Add Firestore read, merge-write, and existence helpers**
   - Fetch a `VideoMetadata` document by `videoId`.
   - Merge-update metadata with `{ merge: true }` so existing fields are preserved.
   - Check `isVideoNew()` before starting duplicate work.

   ```ts
   async function getVideo(videoId: string) {
     const snapshot = await firestore.collection(videoCollectionId).doc(videoId).get();
     return snapshot.data() as VideoMetadata | undefined;
   }

   export async function setVideo(videoId: string, videoMetadata: VideoMetadata) {
     await firestore.collection(videoCollectionId).doc(videoId).set(videoMetadata, { merge: true });
   }

   export async function isVideoNew(videoId: string) {
     const video = await getVideo(videoId);
     return !video;
   }
   ```

2. **Guard processing with status checks**
   - Only run transcoding if the video is new or not already in a `processing` / completed state; mark it `processing` before work begins and update to `processed`/`completed` on success.

3. **Acknowledge Pub/Sub with `200`**
   - Return `200` once handled (or intentionally skipped as already processed) to stop unnecessary redeliveries.

4. **Verify status transitions in Firestore**

   | Before Upload | Processing | After Completion |
   | :--- | :--- | :--- |
   | ![before](../assets/lesson-18-before.png) | ![processing](../assets/lesson-18-processing.png) | ![after](../assets/lesson-18-after.png) |
   | Only `users` exists in Firestore. | Briefly enters `processing` (slightly choppy capture because FFmpeg, Firestore, and Google Cloud move fast haha). | Document reflects the final processed state. |

## Important Details

- **Collection & typing:** Uses `videoCollectionId` and casts Firestore snapshot data to `VideoMetadata | undefined` (note: `snapshot.data()` can still be `undefined` at runtime if missing, so handle `undefined` before reading fields).
- **Race-condition caveat:** A read-then-write check (`isVideoNew` / `getVideo`) reduces accidental retries, though concurrent deliveries can still race unless paired with Firestore transactions or atomic `create()` checks.
- **Retry window note:** Your notes mention a 600-second redelivery cadence; verify the subscription's `ackDeadline` and retry policy in Cloud Pub/Sub if tuning behavior.

## Key Takeaways

- Unacknowledged Cloud Run responses trigger Pub/Sub retries and duplicate Cloud Storage writes.
- Storing status in Firestore (`processing` -> `processed`/`completed`) makes the pipeline safer to replay.
- `{ merge: true }` updates metadata documents without clobbering unrelated fields.

## Related Concepts

- **Firestore Transactions / Atomic Creates:** Stronger idempotency guarantees under concurrent Pub/Sub deliveries.
- **Dead-Letter Topics:** Routing repeatedly failing messages for inspection instead of infinite retries.


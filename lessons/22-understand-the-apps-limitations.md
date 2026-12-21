# 22. Understand the App's Limitations

## Overview

This lesson reviews the architectural limitations, product gaps, and future improvements for the barebones YouTube clone. While the Firebase and Google Cloud foundation scales well, the app currently lacks social/account features, pagination, thumbnails, CDN delivery, adaptive streaming, content moderation, and resilient long-running job handling.

## Key Concepts

- **Push vs. Pull Subscriptions (Pub/Sub):** Push deliveries are bounded by HTTP ack deadlines (600s max in this setup), whereas pull workers can control when messages are polled and acknowledged—though failure handling still requires care.
- **Ack Deadline vs. Processing Timeout:** Cloud Run can allow longer request execution (up to 3600s) than Pub/Sub's 600s ack window, causing connection drops and repeated retries if transcoding runs long.
- **Adaptive Bitrate Streaming (DASH / HLS):** Chunked streaming formats that adjust video quality to bandwidth rather than relying solely on basic Cloud Storage file streaming.
- **CDN & Edge Caching:** Serving processed media from geographically close edge nodes to cut latency and offload origin traffic.
- **Trust & Safety / Moderation:** Automated and human checks needed before publicly serving user-uploaded videos.

## Architecture & Workflow

![architecture](../assets/lesson-1-architecture.png)

```text 
Push-Subscription Retry Hazard:
Pub/Sub Push (600s ack window)
   |
   +--> Cloud Run starts transcoding (may take > 600s)
   +--> Connection closes / times out -> Pub/Sub retries
   +--> Worker may still finish & write to GCS, but ACK never reaches Pub/Sub
   +--> Redelivery loop (mitigated by Firestore status, or addressed via Pull/DLQ)
```

## Implementation

1. **Review current limitations**
   - **Product & UX gaps:** No likes, dislikes, comments, subscriptions, per-user saved state, pagination (capped at 10 videos), thumbnails, or profile displays; sign-in mainly gates uploads, and signed-in/signed-out users see the same feed.
   - **Performance & quotas:** Free/minimal tiers can introduce cold starts or 30s-class waits despite auto-managed GCP/Firebase scaling.
   - **1.1 Long-lived HTTP requests:** Pub/Sub's 600s ack limit vs. Cloud Run's 3600s max request time can close the HTTP connection while transcoding continues. Switching to a **Pull subscription** lets workers poll and ack explicitly (and avoids needing a public/private push endpoint), though unacked messages still return to the queue after the ack deadline.
   - **1.2 Video processing failures:** Marking a video `processing` and failing before acking can leave retries stuck; acking early without a requeue path requires recovery logic (such as resetting status to `undefined` or using a dead-letter topic).
   - **1.3 File upload time limit (not actually a limitation):** Signed URLs expiring after 15 minutes only gate initiating the upload; in-flight uploads can finish after expiry, so the window could even be shortened (e.g., 1 minute).
   - **1.4 Video streaming:** GCS supports basic range/progressive playback, not custom chunking like **DASH** (YouTube) or **HLS** (widely used, e.g., Netflix and parts of YouTube).
   - **1.5 Content Delivery Network:** Adding a CDN reduces latency compared to direct bucket serving.
   - **1.6 Illegal videos:** No moderation or scanning pipeline exists, making public deployment risky.

2. **Plan future work**
   - Show user profile picture and email in the web client.
   - Fix multi-video uploads without requiring a page refresh.
   - Support custom thumbnails, titles, descriptions, and uploader attribution.
   - Add channel subscriptions.
   - Clean up raw videos in Cloud Storage after processing.
   - Serve videos through a CDN.
   - Add unit and integration tests.

## Important Details

- **Auth & feed scope:** Authentication currently exists primarily to authorize uploads rather than personalize feeds.
- **Retry mitigation:** Syncing status in Firestore prevents duplicate transcoding on redelivery, while dead-letter queues and pull workers help manage stuck or failing messages.
- **Portfolio value:** Even with these gaps, the end-to-end architecture is strong resume material—and a great base for re-architecting.

## Key Takeaways

- Auto-scaling GCP/Firebase components do not automatically solve product completeness, moderation, or streaming ergonomics.
- Long transcodes expose mismatches between Pub/Sub push ack deadlines and worker runtimes.
- Signed-URL expiry governs upload start/authorization rather than cutting off an already-started transfer.

## Related Concepts

- **Dead-Letter Topics:** Isolate repeatedly failing Pub/Sub messages instead of looping forever.
- **Idempotent State Machines:** Pair Firestore status transitions with transactional/conditional writes under retries.


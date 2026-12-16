# 01. Demo and Architecture

## Overview

The goal is to build a simplified YouTube clone that supports two core user journeys:

1. **Uploading videos** – Authenticated users can upload videos, which are processed and stored.
2. **Watching videos** – Users can browse uploaded videos and watch individual videos, without needing to sign in.

The project focuses on implementing the core functionality rather than recreating all of YouTube or building a production-ready system.

## High-Level Architecture

![alt text](../assets/lesson-1-architecture.png)

The application uses several Google Cloud and Firebase services, each responsible for a specific part of the system.

| Component | Responsibility |
|---|---|
| **Next.js** | Web client for signing in, uploading, and watching videos. |
| **Cloud Run** | Hosts the Next.js application and video processing workers. |
| **Cloud Storage** | Stores raw and processed video files. |
| **Cloud Pub/Sub** | Queues video upload events for asynchronous processing. |
| **FFmpeg** | Transcodes videos into different resolutions (e.g. 360p, 720p). |
| **Firestore** | Stores video and user metadata. |
| **Firebase Functions** | Provides API endpoints for uploading and retrieving video metadata. |
| **Firebase Auth** | Handles user authentication through Google Sign-In. |

## 1. Video Upload Flow

Only authenticated users should be able to upload videos.

1. The user selects a video to upload.
2. The Next.js client calls a Firebase Function to request a signed upload URL.
3. Firebase Auth verifies the user's identity before the URL is generated.
4. The client uploads the raw video directly to a private Cloud Storage bucket using the signed URL.
5. Cloud Storage publishes an upload event to Cloud Pub/Sub.
6. Pub/Sub delivers the event to a video processing worker hosted on Cloud Run.
7. The worker uses FFmpeg to transcode the video into multiple resolutions.
8. The processed videos are uploaded to Cloud Storage.
9. Video metadata, including processing status and video information, is stored in Firestore.

**Key idea:** Uploading and processing are separate operations. Pub/Sub allows video processing to happen asynchronously rather than making the user wait for it to finish.

## 2. Video Watching Flow

Users can browse and watch videos without signing in.

1. The Next.js client makes an API request to Firebase Functions.
2. Firebase Functions retrieves video metadata from Firestore.
3. The client displays the available videos.
4. When a user selects a video, the client accesses the corresponding processed video stored in Cloud Storage.

**Key idea:** Firestore stores information *about* videos, while Cloud Storage stores the actual video files.

## 3. User Authentication

Firebase Auth handles user authentication through Google Sign-In.

- Users can sign in and out using their Google accounts.
- Authenticated users can upload videos.
- Each user receives a unique ID.
- Firestore stores additional user information (e.g. name and profile picture).

Firebase Auth triggers can automatically create a corresponding Firestore user document when a new user signs up.

## Key Takeaways

- **Cloud Storage:** Stores large video files (raw and processed).
- **Pub/Sub:** Decouples video uploads from video processing through asynchronous messaging.
- **Cloud Run:** Hosts the web application and scalable video processing workers.
- **FFmpeg:** Transcodes videos into different resolutions.
- **Firestore:** Stores video and user metadata, not the actual video files.
- **Firebase Functions:** Provides server-side API endpoints.
- **Firebase Auth:** Handles user authentication and protects upload-related operations.


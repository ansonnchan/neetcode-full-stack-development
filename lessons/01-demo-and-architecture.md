# 01. Demo and Architecture

## Overview

The goal is to build a simplified YouTube clone that supports two core user journeys:

1. **Uploading videos:** Authenticated users can upload videos, which are processed and stored.
2. **Watching videos:** Users can browse uploaded videos and watch individual videos without signing in.

The project focuses on implementing the core functionality rather than recreating all of YouTube or building a production-ready system.

## Learning Objectives

By the end of this lesson, understand how to:

- Identify the main components of a modern full-stack application.
- Understand how frontend, backend, databases, and cloud services interact.
- Explain the difference between storing files and storing metadata.
- Understand asynchronous video processing using message queues.
- Trace the video upload and watching workflows.
- Understand how authentication controls access to protected functionality.

## Key Concepts

- **Client-Server Architecture:** The frontend communicates with backend services through API requests.
- **Asynchronous Processing:** Long-running tasks can be handled in the background without blocking the user's request.
- **Cloud Storage:** Stores large files such as raw and processed videos.
- **Message Queues:** Decouple services by allowing them to communicate through asynchronous messages.
- **Authentication:** Verifies a user's identity and determines access to protected functionality.
- **Metadata:** Information describing a resource, such as a video's title, owner, and processing status.

## Architecture & Workflow

### High-Level Architecture

![High-level application architecture](../assets/lesson-1-architecture.png)

The application uses several Google Cloud and Firebase services, each responsible for a specific part of the system.

| Component | Responsibility |
|---|---|
| **Next.js** | Web client for signing in, uploading, and watching videos. |
| **Cloud Run** | Hosts the Next.js application and video processing workers. |
| **Cloud Storage** | Stores raw and processed video files. |
| **Cloud Pub/Sub** | Queues video upload events for asynchronous processing. |
| **FFmpeg** | Transcodes videos into different resolutions (e.g. 360p, 720p). |
| **Firestore** | Stores video and user metadata. |
| **Firebase Functions** | Provides server-side API endpoints for uploading and retrieving video metadata. |
| **Firebase Auth** | Handles user authentication through Google Sign-In. |

### 1. Video Upload Flow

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

**Key Idea:** Uploading and processing are separate operations. Pub/Sub allows video processing to happen asynchronously rather than making the user wait for it to finish.

### 2. Video Watching Flow

Users can browse and watch videos without signing in.

1. The Next.js client makes an API request to Firebase Functions.
2. Firebase Functions retrieves video metadata from Firestore.
3. The client displays the available videos.
4. When a user selects a video, the client accesses the corresponding processed video stored in Cloud Storage.

**Key Idea:** Firestore stores information *about* videos, while Cloud Storage stores the actual video files.

### 3. User Authentication

Firebase Auth handles user authentication through Google Sign-In.

- Users can sign in and out using their Google accounts.
- Authenticated users can upload videos.
- Each user receives a unique ID.
- Firestore stores additional user information (e.g. name and profile picture).

Firebase Auth triggers can automatically create a corresponding Firestore user document when a new user signs up.

## Implementation

This introductory lesson focuses on understanding the application demo and its architecture rather than implementing individual features.

The main implementation stages covered by the overall project are:

1. Build and deploy the video processing service.
2. Set up Google Cloud Storage and Pub/Sub.
3. Build the Next.js frontend.
4. Integrate Firebase Authentication and Firestore.
5. Implement video upload and retrieval functionality.
6. Deploy the complete web application.

## Important Details

- **Signed Upload URLs:** Allow clients to upload files directly to Cloud Storage without exposing cloud credentials.
- **Asynchronous Processing:** Video transcoding happens in a separate worker rather than within the original upload request.
- **Separation of Responsibilities:** Firestore stores metadata, while Cloud Storage stores video files.
- **Authentication vs. Authorization:** Authentication verifies identity; authorization determines what an authenticated user is allowed to do.

## Key Takeaways

- **Next.js:** Provides the frontend web application.
- **Cloud Run:** Hosts the web application and scalable video processing workers.
- **Cloud Storage:** Stores raw and processed video files.
- **Pub/Sub:** Decouples video uploads from video processing through asynchronous messaging.
- **FFmpeg:** Transcodes videos into different resolutions.
- **Firestore:** Stores video and user metadata, not the actual video files.
- **Firebase Functions:** Provides server-side API endpoints.
- **Firebase Auth:** Handles user authentication and protects upload-related operations.

## Related Concepts

- **Client-Server Architecture:** Separation between frontend clients and backend services.
- **Event-Driven Architecture:** Services communicate through events rather than relying entirely on direct requests.
- **Microservices:** Independent services handle specific responsibilities.
- **Object Storage:** Stores files as objects rather than traditional database records.
- **Message Queues:** Enable asynchronous communication between services.

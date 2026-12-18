# 09. Create Cloud Storage Buckets

## Overview

In this lesson, we create Google Cloud Storage buckets to store raw and processed videos.

We configure the raw video bucket to publish notifications to our existing Google Cloud Pub/Sub topic whenever a new video is uploaded.

This connects the different components of our application, allowing videos to be automatically downloaded, processed by FFmpeg, and uploaded to the processed video bucket without manually triggering the process.

 
## Key Concepts

- **Google Cloud Storage (GCS):** A cloud-based object storage service used to store files such as images, videos, documents, and other binary data.

  Unlike a traditional filesystem, object storage organizes data into buckets containing objects rather than relying on actual directories and files. It is common practice to store large files and media assets in object storage rather than directly inside a relational database.

- **Object Storage:** A storage architecture that manages data as individual objects. Each object contains the file's data, metadata, and a unique identifier (object name).

  For example, a video uploaded to GCS is stored as an object rather than as a traditional file on a server's filesystem.

- **Buckets:** Containers used to organize objects in Google Cloud Storage. Every object belongs to a bucket.

  Bucket names must be globally unique across Google Cloud Storage, not just within your own Google Cloud project.

  For this project, I used:
  - Raw videos: `chanman-raw-videos`
  - Processed videos: `chanman-processed-videos`

  This means someone anywhere in the world cannot create another bucket with either of these exact names while they are already in use.

  *Not necessarily the best naming convention, but it is what it is!*

- **Cloud Storage Notifications:** Notifications allow Google Cloud Storage to publish events when objects are created or changed.

  We configure the raw video bucket to publish notifications to our existing Pub/Sub topic whenever a new video is uploaded.

- **Event-Driven Processing:** Instead of manually triggering video processing, our application reacts automatically to upload events. Cloud Storage publishes a notification, Pub/Sub delivers it to Cloud Run, and our service starts processing the video.

## Architecture & Workflow

We now connect Google Cloud Storage to the Pub/Sub and Cloud Run infrastructure configured in previous lessons.

```text
       User uploads video
               |
               v
     Google Cloud Storage
       (Raw Video Bucket)
               |
               | Object creation event
               v
          Cloud Pub/Sub
             (Topic)
               |
               | Push notification
               v
           Cloud Run
       (Video Processing)
               |
               v
        FFmpeg Conversion
               |
               v
     Google Cloud Storage
    (Processed Video Bucket)
```

The workflow:

1. A user uploads a video to `chanman-raw-videos`.
2. Cloud Storage detects the new object and publishes a notification to our Pub/Sub topic.
3. Pub/Sub delivers the notification to our Cloud Run service.
4. Cloud Run downloads the original video and processes it using FFmpeg.
5. The converted video is uploaded to `chanman-processed-videos`.

The important part is that **we don't need to manually trigger processing after uploading a video.** The event notification automatically starts the workflow.

## Implementation

### 1. Create the Raw Video Bucket

In the Google Cloud Console, navigate to Cloud Storage and create a new bucket.

We use the following name:

```text
chanman-raw-videos
```

This bucket stores the original videos uploaded by users.

### 2. Create the Processed Video Bucket

Create a second bucket:

```text
chanman-processed-videos
```

This bucket stores the videos after they have been converted by FFmpeg.

Keeping the two buckets separate makes it easier to distinguish between original uploads and processed videos.

### 3. Configure Cloud Storage Notifications

We want every new video uploaded to the raw video bucket to trigger our existing Pub/Sub workflow.

Configure the raw video bucket to publish object creation notifications to the Pub/Sub topic created in the previous lesson.

This allows Cloud Storage to notify Pub/Sub whenever a new object is uploaded.

### 4. Test the Video Processing Workflow

Upload a test video called `example.mp4` to the raw video bucket.

![Uploaded video to process bucket](../assets/lesson-9-processed-videos.png)

We can then inspect the Cloud Run logs to verify that our service received the notification and successfully processed the video.

![Successful video processing logs](../assets/lesson-9-successful-logs.png)

After processing finishes, we should see a new video in the processed video bucket.

![Processed videos in bucket](../assets/lesson-9-upload-videos.png)

This confirms that our end-to-end workflow is working:
- The original video was uploaded.
- Pub/Sub delivered the notification.
- Cloud Run processed the video.
- The processed video was uploaded to the destination bucket.

## Important Details

### Bucket Naming

Bucket names must be globally unique across Google Cloud Storage.

For this project:

| Bucket | Name | Purpose |
|---|---|---|
| Raw videos | `chanman-raw-videos` | Stores original uploads. |
| Processed videos | `chanman-processed-videos` | Stores converted videos. |

### Configuration Must Match

One issue I encountered was forgetting to update the bucket names in my Docker image after changing the configuration in Google Cloud.

Initially, my application was configured with example bucket names. I subsequently created the actual buckets using:

- `chanman-raw-videos`
- `chanman-processed-videos`

However, I forgot to rebuild and push the Docker image containing the updated configuration.

As a result, Cloud Run was still running an older version of the application that referenced the previous bucket names.

The logs showed a bucket name mismatch error.

![Bucket name mismatch error](../assets/lesson-9-incorrect.png)

**Lesson learned:** Changing configuration in Google Cloud does not automatically update the configuration inside an already-built Docker image.

After updating the bucket names, I rebuilt and pushed the Docker image.

Once Cloud Run deployed the updated image, the workflow worked as expected.

### Why Didn't I Need to Upload the Video Again?

An interesting thing I noticed was that after deploying the corrected Docker image, the service processed the video without me manually uploading it again.

This is because Pub/Sub retains undelivered messages and retries delivery when necessary.

The original upload notification had not been successfully acknowledged, so Pub/Sub was able to deliver it again after the service became available with the corrected configuration.

This demonstrates an important benefit of message durability: temporary failures don't necessarily mean that the original event is lost.

## Key Takeaways

- Google Cloud Storage is an object storage service used to store files independently of our application and database.
- Buckets organize objects and must have globally unique names.
- We use separate buckets to distinguish between raw and processed videos.
- Cloud Storage can publish object creation notifications to Pub/Sub.
- Pub/Sub automatically delivers notifications to our Cloud Run service, triggering video processing.
- Configuration changes must be reflected in the deployed application, not just in the Google Cloud Console.
- Pub/Sub's message retention and retry mechanisms help our application recover from temporary failures.

## Related Concepts

- **Object Storage:** Storage architecture that organizes data into objects within buckets.
- **Google Cloud Storage:** Managed object storage service used for our video files.
- **Cloud Pub/Sub:** Messaging service that receives and distributes storage notifications.
- **Cloud Run:** Runs our containerized video-processing application.
- **Event-Driven Architecture:** Allows services to react automatically to events such as file uploads.
- **Docker Images:** Package our application and its configuration for deployment.
- **Infrastructure as Code (IaC):** Tools such as Terraform can automate the creation and configuration of cloud resources.

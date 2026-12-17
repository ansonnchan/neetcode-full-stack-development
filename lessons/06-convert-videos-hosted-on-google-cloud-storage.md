# 06. Convert Videos Hosted on Google Cloud Storage

## Overview

In this lesson, we extend our video-processing service to work with videos stored in Google Cloud Storage (GCS).

Previously, our service processed videos stored locally. Now, we want to automate this process using cloud storage:

1. A user uploads a raw video to a Google Cloud Storage bucket.
2. Cloud Pub/Sub sends a notification that a new video has been uploaded.
3. Our Express API receives the notification and downloads the video.
4. FFmpeg converts the video to 360p.
5. The processed video is uploaded to a separate Google Cloud Storage bucket.
6. Temporary local files are deleted.

This introduces cloud storage, event-driven processing, and asynchronous programming.

## Key Concepts

- **Google Cloud Storage (GCS):** A cloud object storage service that allows us to store and retrieve files. We use it to store raw and processed videos rather than relying on local storage.

- **Buckets:** Containers used to organize objects in Google Cloud Storage. Bucket names must be globally unique across GCS, so names such as `example-videos` may already be taken. We use separate buckets to organize raw and processed videos.

- **Google Cloud Storage Client Library:** The official Node.js library (`@google-cloud/storage`) that allows our application to interact with GCS programmatically. We initialize a `Storage` instance and use it to access buckets, download files, and upload processed videos.

- **Promises:** A Promise represents the eventual completion or failure of an asynchronous operation. It can be in one of three states:
  - `pending`: The operation is still running.
  - `fulfilled`: The operation completed successfully.
  - `rejected`: The operation failed.

  For example, downloading a video from GCS takes time. Instead of blocking the entire application while waiting, the operation returns a Promise that eventually resolves when the download finishes or rejects if an error occurs.

- **Async/Await:** JavaScript syntax that makes working with Promises easier to read. An `async` function always returns a Promise, and `await` pauses execution within that function until the Promise settles.

  For example:

  ```typescript
  async function downloadVideo() {
      await downloadRawVideo("video.mp4");
      console.log("Download completed.");
  }
  ```

  The log statement only executes after the download succeeds. If the Promise rejects, execution jumps to the nearest error handler unless the error is caught.

- **Error Handling:** Cloud operations can fail for various reasons, including invalid messages, network interruptions, missing files, insufficient permissions, or corrupted data. We use `try/catch` blocks to handle errors, log useful information, and clean up temporary files when necessary.

- **Cloud Pub/Sub:** A messaging service that allows different parts of an application to communicate asynchronously. When a video is uploaded to our raw video bucket, a notification is published. Our service receives that notification and starts processing the video.

- **Object Lifecycle and Cleanup:** We temporarily download and process videos locally. Once processing finishes, we remove the temporary files to prevent unnecessary disk usage. We may also delete raw videos from cloud storage depending on our storage requirements.

## Architecture & Workflow

### Overall Workflow

Our video-processing service now follows an event-driven architecture.

```text
        User uploads a video
                 |
                 v
    Google Cloud Storage
       (Raw Video Bucket)
                 |
                 v
          Cloud Pub/Sub
          (Notification)
                 |
                 v
       Express API Endpoint
         POST /process-video
                 |
                 v
       Download Raw Video
                 |
                 v
       Local Raw Video Folder
                 |
                 v
         FFmpeg Conversion
             (360p)
                 |
                 v
     Local Processed Video Folder
                 |
                 v
      Upload Processed Video
                 |
                 v
   Google Cloud Storage
   (Processed Video Bucket)
                 |
                 v
       Delete Temporary Files
                 |
                 v
        Processing Complete
```

### Storage Configuration

We use two separate buckets:

- **Raw Video Bucket:** Stores videos uploaded by users before processing.
- **Processed Video Bucket:** Stores the converted videos that users can access.

We also maintain two local directories:

- `./raw-videos`: Stores downloaded source videos temporarily.
- `./processed-videos`: Stores converted videos temporarily before uploading them.

Separating local temporary storage from cloud storage allows FFmpeg to process files locally while GCS handles persistent storage.

## Implementation

### 1. Initialize Google Cloud Storage

We use the official Google Cloud Storage Node.js library to interact with our buckets.

```typescript
import { Storage } from "@google-cloud/storage";

const storage = new Storage();

const rawVideoBucketName = "example-videos";
const processedVideoBucketName = "example-processed-videos";

const localRawVideoPath = "./raw-videos";
const localProcessedVideoPath = "./processed-videos";
```

The `Storage` instance provides access to Google Cloud Storage.

We use `storage.bucket()` to reference a bucket and perform operations on its objects.

**Important:** Bucket names must be globally unique. Replace the example names with available bucket names in your Google Cloud project.

### 2. Convert the Video Locally

We move the FFmpeg conversion logic into its own reusable function rather than keeping it directly inside our Express endpoint.

```typescript
export function convertVideo(
    rawVideoName: string,
    processedVideoName: string
): Promise<void> {
    return new Promise<void>((resolve, reject) => {
        ffmpeg(`${localRawVideoPath}/${rawVideoName}`)
            .outputOptions("-vf", "scale=-1:360")
            .on("end", () => {
                console.log("Video processing finished successfully.");
                resolve();
            })
            .on("error", (err) => {
                console.error(`An error occurred: ${err.message}`);
                reject(err);
            })
            .save(`${localProcessedVideoPath}/${processedVideoName}`);
    });
}
```

**Why do we return a Promise?**

FFmpeg processes videos asynchronously. We cannot assume conversion will finish immediately after calling `.save()`.

We wrap the FFmpeg operation in a Promise so that other functions can wait for the conversion to finish.

- `resolve()` indicates that FFmpeg successfully finished processing.
- `reject(err)` indicates that FFmpeg encountered an error.

This allows us to use `await convertVideo(...)` elsewhere in our application.

### 3. Download the Raw Video

Before processing a video, we need to download it from the raw video bucket to our local filesystem.

```typescript
export async function downloadRawVideo(fileName: string) {
    await storage
        .bucket(rawVideoBucketName)
        .file(fileName)
        .download({
            destination: `${localRawVideoPath}/${fileName}`
        });

    console.log(
        `gs://${rawVideoBucketName}/${fileName} downloaded to ${localRawVideoPath}/${fileName}.`
    );
}
```

The `.download()` method returns a Promise.

We use `await` so that the success message is only logged after the download completes successfully.

Without `await`, the application could log that the download succeeded before the operation actually finished.

Because this function is declared `async`, it also returns a Promise automatically.

### 4. Upload the Processed Video

After FFmpeg finishes converting the video, we upload the result to our processed video bucket.

```typescript
export async function uploadProcessedVideo(fileName: string) {
    const bucket = storage.bucket(processedVideoBucketName);

    await bucket.upload(`${localProcessedVideoPath}/${fileName}`, {
        destination: fileName
    });

    console.log(
        `gs://${processedVideoBucketName}/${fileName} uploaded from ${localProcessedVideoPath}/${fileName}.`
    );

    await bucket.file(fileName).makePublic();
}
```

We use `.upload()` to transfer the local processed video into GCS.

We then call `.makePublic()` to allow anyone to access the uploaded video.

**Why make the video public?**

For this simplified YouTube clone, we only support publicly accessible videos.

Real video platforms support different visibility settings, such as:
- Public: Anyone can access the video.
- Unlisted: Anyone with the link can access the video.
- Private: Only authorized users can access the video.

We use public access for simplicity, although a production application should generally consider signed URLs or authenticated access instead of making every uploaded object public.

### 5. Handle the Cloud Pub/Sub Notification

We now simplify our `/process-video` endpoint by having it receive a Cloud Pub/Sub notification instead of directly receiving a video file.

```typescript
app.post("/process-video", (req, res) => {
    let data;

    try {
        const message = Buffer
            .from(req.body.message.data, "base64")
            .toString("utf8");

        data = JSON.parse(message);

        if (!data.name) {
            throw new Error("Invalid message payload received");
        }
    } catch (error) {
        console.error(error);
        return res.status(400).send("Bad Request: missing filename.");
    }
});
```

**How does this work?**

When a new video is uploaded to our raw video bucket, Google Cloud Pub/Sub receives a notification.

Pub/Sub sends an HTTP request to our endpoint containing a message.

The message data is Base64-encoded, so we:

1. Decode the message using `Buffer.from(..., "base64")`.
2. Convert the decoded data into a UTF-8 string.
3. Parse the JSON payload.
4. Extract the uploaded video's filename using `data.name`.

We validate the payload before attempting to process the video.

### 6. Put Everything Together

Now we can connect the individual functions into a complete processing workflow.

```typescript
app.post("/process-video", async (req, res) => {
    let data;

    try {
        const message = Buffer
            .from(req.body.message.data, "base64")
            .toString("utf8");

        data = JSON.parse(message);

        if (!data.name) {
            throw new Error("Invalid message payload received");
        }
    } catch (error) {
        console.error(error);
        return res.status(400).send("Bad Request: missing filename.");
    }

    const inputFileName = data.name;
    const outputFileName = `processed-${inputFileName}`;

    // Download the raw video from cloud storage
    await downloadRawVideo(inputFileName);

    // Convert the video to 360p
    try {
        await convertVideo(inputFileName, outputFileName);
    } catch (error) {
        await Promise.all([
            deleteRawVideo(inputFileName),
            deleteProcessedVideo(outputFileName)
        ]);

        console.error(error);
        return res.status(500).send(
            "Internal Server Error: video conversion failed."
        );
    }

    // Upload the processed video to cloud storage
    await uploadProcessedVideo(outputFileName);

    // Delete temporary local files
    await Promise.all([
        deleteRawVideo(inputFileName),
        deleteProcessedVideo(outputFileName)
    ]);

    res.status(200).send("Video processed successfully.");
});
```

The endpoint now coordinates the entire workflow:

1. Receives and validates the Pub/Sub notification.
2. Extracts the uploaded video's filename.
3. Downloads the raw video from GCS.
4. Converts the video to 360p using FFmpeg.
5. Uploads the processed video to GCS.
6. Deletes temporary local files.
7. Returns a successful response.

### 7. Error Handling and Cleanup

Cloud operations are not guaranteed to succeed.

For example:
- A video might not exist in the specified bucket.
- A download might fail due to a network interruption.
- FFmpeg might fail to process a corrupted video.
- An upload might fail because of insufficient permissions.
- The application might encounter an unexpected error.

We want to handle these failures gracefully.

**What does graceful error handling mean?**

It means that when something goes wrong, our application should:

- Log useful error information so we can investigate the problem.
- Avoid reporting success when an operation has failed.
- Clean up temporary files that are no longer needed.
- Return an appropriate HTTP response.
- Avoid leaving partially processed data behind whenever possible.

For example, if video conversion fails, we remove the temporary raw and processed files using `Promise.all()`.

`Promise.all()` allows us to run multiple independent asynchronous operations concurrently and wait until all of them settle successfully. If one rejects, the returned Promise rejects immediately, although the other operations continue running.

**Important distinction:** `await` does not automatically prevent race conditions or concurrency issues. It ensures that dependent operations execute in the correct sequence. We use it to ensure that downloading finishes before conversion begins, and conversion finishes before uploading begins.

Independent cleanup operations can run concurrently with `Promise.all()`.


## Key Takeaways

- Google Cloud Storage allows us to store and retrieve videos without relying on local storage.
- Bucket names must be globally unique.
- The official GCS client library lets us interact with cloud storage programmatically.
- Promises represent the eventual result of asynchronous operations.
- `async` and `await` make asynchronous code easier to read and coordinate.
- Cloud Pub/Sub enables event-driven processing by notifying our application when a new video is uploaded.
- Error handling and cleanup are important when working with unreliable network and cloud operations.
- `Promise.all()` allows independent asynchronous operations to run concurrently.
- In a production implementation, consider retries, duplicate notifications, concurrent processing, and cleanup after unexpected failures.

## Related Concepts

- **Google Cloud Storage:** Object storage service used to persist raw and processed videos.
- **Cloud Pub/Sub:** Messaging service used to notify our application about new uploads.
- **Event-Driven Architecture:** Architecture in which components communicate through events rather than directly invoking one another.
- **Promises:** JavaScript objects representing the eventual completion or failure of asynchronous operations.
- **Async/Await:** Syntax for writing Promise-based asynchronous code.
- **Promise.all():** Executes multiple independent Promise-based operations concurrently.
- **Application Default Credentials (ADC):** Google Cloud's standard mechanism for obtaining application credentials.
- **Idempotency:** Ensuring that processing the same notification more than once does not produce unintended side effects.
- **Retry Mechanisms:** Allow failed operations to be attempted again when failures are temporary.


# 04. Process Videos Locally

## Overview

Build a local video processing endpoint using Express and FFmpeg to convert input videos into lower-resolution formats (e.g. 360p and 440p).

This lesson introduces FFmpeg, video scaling, asynchronous processing, and error handling.


## Key Concepts

- **FFmpeg:** A multimedia framework used to process, convert, and manipulate audio and video files. It supports operations such as resizing, encoding, and format conversion.
- **fluent-ffmpeg:** A Node.js library that provides a convenient API for constructing and executing FFmpeg commands.
- **Express Middleware (`express.json()`):** Parses incoming JSON request bodies and makes the parsed data available through `req.body`.
- **Asynchronous Processing:** Video processing takes time, so the application must handle completion and errors through asynchronous callbacks rather than assuming the operation finishes immediately.
- **HTTP Status Codes:**
  - `200 OK`: The requested operation completed successfully.
  - `400 Bad Request`: The client provided missing or invalid input.
  - `500 Internal Server Error`: An unexpected server-side error occurred during processing.

## Architecture & Workflow

```text
app.post("/process-video", (req, res) => {
    const inputFilePath = req.body.inputFilePath
    const outputFilePath = req.body.outputFilePath

    if (!inputFilePath || !outputFilePath) {
        return res.status(400).send("Bad Request: Missing file paths.")
    }

    if (typeof inputFilePath !== "string" || typeof outputFilePath !== "string") {
        return res.status(400).send("Bad Request: Invalid file paths.")
    }

    ffmpeg(inputFilePath)
        .outputOptions("-vf", "scale=-1:360") // 360p
        .on("end", () => {
            return res.status(200).send("Video Processing finished successfully.")
        })
        .on("error", (err) => {
            console.log(`An error occured: ${err.message}$`)
            res.status(500).send(`Internal Server Error: ${err.message}`)
        })
        .save(outputFilePath)

})
```
The application exposes a local POST endpoint that accepts input and output file paths.

**Processing workflow:**

1. Client sends a POST request to `/process-video` containing the input and output file paths.
2. Express parses the JSON request body using `express.json()`.
3. The endpoint validates the provided file paths.
4. FFmpeg reads the input video and applies the requested scaling filter.
5. The processed video is written to the output path.
6. The endpoint responds when processing completes or returns an error if processing fails.

**Important:** This is local file processing because the endpoint receives filesystem paths rather than uploading video data or downloading it from cloud storage.

## Implementation

1. **Configure Express middleware**
   - Register `express.json()` to parse incoming JSON request bodies.
   - This allows the endpoint to access `inputFilePath` and `outputFilePath` through `req.body`.

2. **Create the processing endpoint**
   - Define a `POST /process-video` route.
   - Extract and validate the input and output file paths.
   - Return `400 Bad Request` if either path is missing or not a string.

3. **Configure FFmpeg**
   - Pass the input file path to `ffmpeg()`.
   - Apply the video scaling filter using `.outputOptions("-vf", "scale=-1:360")`.
   - Save the processed video to the specified output path using `.save()`.

4. **Handle asynchronous events**
   - Register an `end` event listener to respond when processing finishes.
   - Register an `error` event listener to handle processing failures.
   - Return `200 OK` only after successful completion, rather than immediately after starting FFmpeg.

## Important Details

### Video Scaling

`-vf` specifies a video filter.

`scale=-1:360`:
- Sets the output height to 360 pixels.
- Uses `-1` to automatically calculate the width.
- Preserves the video's original aspect ratio.

The same approach can be used for other resolutions, such as 440p:

- 360p: `scale=-1:360`
- 440p: `scale=-1:440`

### FFmpeg Event Handling

- **`.on("end", callback)`**: Registers a callback that executes when video processing finishes successfully.
- **`.on("error", callback)`**: Registers a callback that executes if FFmpeg encounters an error.
- **`.save(outputFilePath)`**: Starts the FFmpeg processing operation and writes the output to the specified file.

**Important:** Register event listeners before calling `.save()` so that completion and error events are not missed.

### Asynchronous Execution

FFmpeg processing is asynchronous. Calling `.save()` starts the operation but does not wait for it to finish.

Therefore, placing `res.status(200).send()` immediately after `.save()` would send a response before the video has necessarily finished processing.

Instead, send the success response inside the `end` callback.

This ensures that `200 OK` means processing has actually completed successfully.

### Error Handling

- `400 Bad Request`: Missing or invalid request parameters.
- `500 Internal Server Error`: FFmpeg encounters a processing error.

A common issue is running out of memory when processing large video files. Video processing can be resource-intensive, particularly when working with high-resolution input videos.

## Key Takeaways

- FFmpeg handles the actual video processing, while `fluent-ffmpeg` provides a Node.js interface.
- Express middleware is required to parse incoming JSON request bodies.
- Video scaling can be configured using FFmpeg's `scale` filter.
- `.save()` starts the processing operation; it does not wait for completion.
- Use FFmpeg's `end` and `error` events to handle asynchronous execution.
- Send the success response only after processing has completed.

## Related Concepts

- **Express Routing:** Defining HTTP endpoints to handle client requests.
- **Middleware:** Processing incoming requests before they reach route handlers.
- **Asynchronous JavaScript:** Callbacks, promises, and event-driven execution.
- **FFmpeg Filters:** Applying transformations such as scaling, cropping, and compression.
- **Cloud Video Processing:** Moving video processing from local machines to cloud infrastructure for scalability.


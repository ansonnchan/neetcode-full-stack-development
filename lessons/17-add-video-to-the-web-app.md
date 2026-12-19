# 17. Add Video to the Web App

## Overview

This lesson wires direct-to-bucket video uploads into the frontend web application using the `generateUploadUrl` callable function from Lesson 16. It covers configuring Cloud Storage CORS for browser `PUT` uploads, building the `uploadVideo()` helper, creating an interactive `Upload` component (with a Heroicons video icon), guarding the UI with `user && <Upload />`, and verifying end-to-end transcoding from the raw bucket to the processed bucket.

## Key Concepts

- **CORS Policy (Cross-Origin Resource Sharing):** A browser-enforced security mechanism that blocks cross-origin requests unless the target origin is allowed. Non-browser HTTP clients (such as Thunder Client or `curl`) do not enforce CORS the same way.
- **Direct Signed-URL Upload (`PUT`):** Uploads the raw `File` directly to Cloud Storage using the signed URL returned by `generateUploadUrl`, keeping large video payloads off application servers.
- **Optional Chaining (`?.`):** Safely accesses nested properties (such as `response?.data?.url`) when a value may be `null` or `undefined`.
- **Conditional UI Gating (`user && <Upload />`):** Prevents signed-out users from seeing or triggering the upload control in the UI.
- **Error Boundaries Around Async I/O (`try / catch`):** Catches upload or network failures and surfaces feedback to the user.

## Architecture & Workflow

```text
Signed-In User (Navbar: user && <Upload/>)
        |
        +--> Select video file (<input type="file" accept="video/*" />)
        |
        v
uploadVideo(file)
        |
        +--> 1. generateUploadUrl({ fileExtension })
        +--> 2. fetch(response?.data?.url, { method: "PUT", body: file, headers: { "Content-Type": file.type } })
        |
        v
Raw Storage Bucket
        |
        v  (Transcoding pipeline)
Processed Storage Bucket
```

## Implementation

1. **Configure Cloud Storage CORS**
   - Allow `PUT` requests and the `Content-Type` header on the raw-video bucket.
   - The notes use `"origin": ["*"]` for quick testing, but in production you should restrict `origin` to the exact domain(s) where the web app is hosted.

   ```json
   [
     {
       "origin": ["*"],
       "responseHeader": ["Content-Type"],
       "method": ["PUT"],
       "maxAgeSeconds": 3600
     }
   ]
   ```

2. **Add the client upload helper (`uploadVideo`)**
   - Request a signed URL using the file's extension, then `PUT` the `File` with its `Content-Type` header.

   ```ts
   export async function uploadVideo(file: File) {
     const response: any = await generateUploadUrl({
       fileExtension: file.name.split(".").pop(), // get the file extension from the file name
     });

     // Upload file via the signed URL generated in the previous lesson
     await fetch(response?.data?.url, {
       method: "PUT",
       body: file,
       headers: {
         "Content-Type": file.type,
       },
     });

     return;
   }
   ```

3. **Build the `Upload` component (starting from the icon shell, then wiring handlers)**
   - Mark as a Client Component (`"use client"`) and use the SVG icon imported from Heroicons.
   - Wrap the upload call in `try / catch` so failures are surfaced cleanly.

   ```tsx
   "use client";

   import { Fragment } from "react";
   import { uploadVideo } from "../firebase/functions";
   import styles from "./upload.module.css";

   export default function Upload() {
     const handleFileChange = (event: React.ChangeEvent<HTMLInputElement>) => {
       const file = event.target.files?.item(0);
       if (file) {
         handleUpload(file);
       }
     };

     const handleUpload = async (file: File) => {
       try {
         const response = await uploadVideo(file);
         alert(`Video uploaded successfully! Response: ${JSON.stringify(response)}`);
       } catch (error) {
         alert(`Failed to upload file: ${error}`);
       }
     };

     return (
       <Fragment>
         <input
           id="upload"
           className={styles.uploadInput}
           type="file"
           accept="video/*"
           onChange={handleFileChange}
         />
         <label htmlFor="upload" className={styles.uploadButton}>
           <svg
             xmlns="[http://www.w3.org/2000/svg](http://www.w3.org/2000/svg)"
             fill="none"
             viewBox="0 0 24 24"
             strokeWidth={1.2}
             stroke="currentColor"
             className="size-6"
           >
             <path
               strokeLinecap="round"
               strokeLinejoin="round"
               d="m15.75 10.5 4.72-4.72a.75.75 0 0 1 1.28.53v11.38a.75.75 0 0 1-1.28.53l-4.72-4.72M4.5 18.75h9a2.25 2.25 0 0 0 2.25-2.25v-9a2.25 2.25 0 0 0-2.25-2.25h-9A2.25 2.25 0 0 0 2.25 7.5v9a2.25 2.25 0 0 0 2.25 2.25Z"
             />
           </svg>
         </label>
       </Fragment>
     );
   }
   ```

  > Note: Most of the HTML/JSX inside `<label>` above is just copied and pasted from Heroicons.

4. **Gate rendering on authentication and verify**
   - Render `{user && <Upload />}` so signed-out users cannot see the upload button.
   - Check browser DevTools Network activity during upload and confirm both buckets in Google Cloud Console.

   ![upload in web](../assets/lesson-17-web.png)


Here we can now successfully upload videos while signed in and as shown in the networking tab , we get a 200 OK. It is not shown in the below screenshot but we did infact get an alert telling us we successfully uploaded it.

   ![show network when uploading](../assets/lesson-17-networking.png)


   Further, we can determine that we in fact uploaded and correctly processed it by heading to the Google Console and check the raw and processed buckets.

   In our example, `ZE7UMMVj7MgCQubpGaqAzAxDhc53-1797719995599.mp4` is the ID of our uploaded video and was transcoded to `processed-ZE7UMMVj7MgCQubpGaqAzAxDhc53-1797719995599.mp4`. 

   Its size also went from 1.6 MB to 417KB which shows our compression service is also working (though given it's done from the FFMPEG size, we can be pretty confident in its reliability).


   | Raw Bucket | Processed Bucket |
   | :--- | :--- |
   | ![raw bucket](../assets/lesson-17-raw-bucket-upload.png) | ![processed](../assets/lesson-17-processed-videos-upload.png) |


## Key Takeaways

- Browser `PUT` uploads to signed URLs require matching CORS configuration on the target bucket.
- `uploadVideo()` pairs `generateUploadUrl` with a `fetch(..., { method: "PUT" })` request forwarding `file.type`.
- Combining `user && <Upload />` in the UI with `try / catch` error handling makes the upload flow safer and easier to debug.

## Related Concepts

- **Preflight Requests (`OPTIONS`):** Browsers send preflight checks before custom/cross-origin `PUT` uploads; `maxAgeSeconds` caches that response.
- **Content-Type Validation:** Ensuring the uploaded object's MIME type matches the signed URL expectations and file extension.


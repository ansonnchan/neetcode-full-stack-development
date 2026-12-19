# 16. Add the Upload Video Function

## Overview

Briefly describe what the lesson covers and what will be built or accomplished.

## Learning Objectives

By the end of this lesson, understand how to:

- 
- 
- 
export const generateUploadUrl = onCall({maxInstances: 1}, async (request) => {
  // Check authentication before accessing the caller's UID.
  if (!request.auth) {
    throw new HttpsError(
      "unauthenticated",
      "The function must be called while authenticated.",
    );
  }

  const auth = request.auth;
  const data = request.data;
  const bucket = storage.bucket(rawVideoBucketName);

  // The client provides the file extension in the callable request data.
  // Timestamp-based names are unlikely to collide for a given user.
  const filename = `${auth.uid}-${Date.now()}.${data.fileExtension}`;

  // Generate a v4 signed URL for this specific file.
  const [url] = await bucket.file(filename).getSignedUrl({
    version: "v4",
    action: "write",
    expires: Date.now() + 15 * 60 * 1000, // 15 minutes
  });

  return {url, filename};
});


## Key Concepts

Important technologies, tools, and concepts introduced.

- **Concept 1:** Explanation.
- **Concept 2:** Explanation.
- **Concept 3:** Explanation.

## Architecture & Workflow

Explain how the components introduced in this lesson fit into the overall application.

Include architecture diagrams or workflow diagrams where useful.

## Implementation

Summarize the implementation steps and important technical details.

1. 
2. 
3. 

## Important Details

Capture anything worth remembering, such as:

- Important configurations and environment variables.
- Dependencies and packages.
- API endpoints and request/response formats.
- Commands and development workflows.
- Important implementation decisions.

## Key Takeaways

- 
- 
- 

## Related Concepts

- **Concept:** Relationship or connection.

## Review

- [ ] Can I explain what was implemented?
- [ ] Do I understand how the relevant components work?
- [ ] Can I reproduce the implementation independently?
- [ ] Can I explain how this fits into the overall application?
- [ ] Can I troubleshoot common issues?
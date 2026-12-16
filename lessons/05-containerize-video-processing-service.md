# 05. Dockerizing the Video Processing Service

## Overview

Docker allows us to package an application together with its dependencies and configuration into a consistent, isolated environment.

This solves the common problem of an application working on one machine but failing on another because of differences in installed software, dependencies, or environment configuration.


## Key Concepts

- **Docker:** A platform for building, running, and managing containers. It helps ensure applications run consistently across different environments.

- **Docker Image:** A blueprint or template containing everything needed to run an application, including its code, runtime, dependencies, and configuration. Images are used to create containers.

- **Docker Container:** A running instance of a Docker image. Containers run in isolated environments, with their own filesystem, processes, and networking configuration.

- **Dependencies and Environment Consistency:** Applications often rely on external dependencies that may not be installed on every machine. For example, our video-processing service requires FFmpeg. Without it, the service cannot process videos. By including FFmpeg in our Docker image, we ensure it is available wherever the container runs.

- **Multi-stage Builds:** Docker supports multiple build stages within a Dockerfile. We can use one stage to build the application and another to prepare the production environment. This helps keep the final image smaller by excluding unnecessary build tools and development dependencies.

- **Thunder Client:** A VS Code extension for testing REST APIs. We use it to send HTTP requests to our video-processing endpoint and inspect the responses without needing a separate API client.

### Testing the Video Processing Endpoint

We use Thunder Client to send a request to our `/process-video` endpoint.

![Thunder Client request](../assets/lesson-5-thunder-client.png)

The request successfully compresses the video from **1.6 MB to 418 KB**, demonstrating that our local video-processing service is working as expected.

| Original Video | Compressed Video |
|---|---|
| ![Original video](../assets/lesson-5-original.png) | ![Compressed video](../assets/lesson-5-compressed.png) |

## Architecture & Workflow

Our Dockerfile defines how the video-processing application is packaged into a Docker image.

We use a multi-stage build:

1. **Builder stage:** Installs dependencies, copies the application source code, and compiles the TypeScript application into JavaScript.
2. **Production stage:** Creates a clean runtime environment, installs FFmpeg and production dependencies, and copies the compiled application from the builder stage.
3. **Container runtime:** Docker creates a container from the resulting image and starts the application.

### Dockerfile

```dockerfile
# Builder stage
FROM node:18 AS builder

# Set the working directory
WORKDIR /app

# Copy package files
COPY package*.json ./

# Install dependencies
RUN npm install

# Copy application source code
COPY . .

# Compile TypeScript into JavaScript
RUN npm run build


# Production stage
FROM node:18

# Install FFmpeg
RUN apt-get update && apt-get install -y ffmpeg

# Set working directory
WORKDIR /app

# Copy package files
COPY package*.json ./

# Install production dependencies only
RUN npm install --only=production

# Copy compiled application from builder stage
COPY --from=builder /app/dist ./dist

# Document the port used by the application
EXPOSE 3000

# Start the application
CMD ["npm", "run", "serve"]
```

### Understanding the Dockerfile

| Instruction | Purpose |
|---|---|
| `FROM` | Specifies the base image and starts a new build stage. |
| `WORKDIR` | Sets the working directory inside the container. |
| `COPY` | Copies files from the host or another build stage into the image. |
| `RUN` | Executes commands while building the image. |
| `EXPOSE` | Documents the port the application listens on. |
| `CMD` | Defines the default command executed when the container starts. |

**Why use two stages?**

The builder stage contains everything needed to compile the application, including development dependencies.

The production stage only contains what is needed to run the compiled application. It installs production dependencies and FFmpeg, then copies the compiled `dist` directory from the builder stage.

This avoids carrying unnecessary build dependencies into the final production image.

## Implementation

1. Created a Dockerfile using the official Node.js 18 image as the base image.
2. Configured a builder stage to install dependencies and compile the TypeScript application.
3. Created a production stage that installs FFmpeg and production dependencies.
4. Copied the compiled application from the builder stage into the production image.
5. Configured the container to expose port 3000 and start the application using `npm run serve`.
6. Tested the video-processing endpoint using Thunder Client and verified that the video was successfully compressed.

## Important Details

### Dependencies

- **Node.js 18:** Runtime environment for our application.
- **FFmpeg:** External command-line tool used for video processing.
- **Express:** Node.js framework used to expose our REST API.
- **fluent-ffmpeg:** Node.js library used to interact with FFmpeg.

**Important:** Installing `fluent-ffmpeg` through npm does not install the FFmpeg executable itself. Both are required.

### Important Docker Instructions

- `RUN` executes commands during image construction.
- `CMD` executes the default startup command when a container runs.
- `COPY --from=builder` copies files between Docker build stages.
- `EXPOSE 3000` documents the application's intended listening port; it does not automatically publish the port to the host.

### Common Commands

```bash
# Build the Docker image
docker build -t video-processing-service .

# Run the container and map host port 3000 to container port 3000
docker run -p 3000:3000 video-processing-service

# List running containers
docker ps

# List available images
docker images

# Stop a running container
docker stop <container-id>
```

## Key Takeaways

- Docker packages an application and its dependencies into a portable image.
- Images are templates; containers are running instances of those images.
- Docker helps eliminate environment inconsistencies between development and production.
- External dependencies such as FFmpeg must be installed in the container if the application relies on them.
- Multi-stage builds separate application compilation from the production runtime, helping reduce the final image size.
- Docker images can be deployed to production environments, allowing applications to run consistently across different machines.

## Related Concepts

- **Docker Compose:** Defines and runs applications involving multiple containers, such as an API and database.
- **Container Registry:** Stores and distributes Docker images (e.g., Docker Hub, Google Artifact Registry).
- **CI/CD:** Automates building, testing, and deploying Docker images.
- **Cloud Run:** A managed platform that can deploy and run containerized applications without managing servers.
- **Environment Variables:** Allow configuration such as API keys, ports, and environment-specific settings to be supplied at runtime.


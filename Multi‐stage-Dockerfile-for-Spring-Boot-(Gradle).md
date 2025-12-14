This explains the following Dockerfile and why it’s an improvement over a single-stage `COPY . .` + `gradle build` approach.

```dockerfile
FROM amazoncorretto:17 AS build
WORKDIR /workspace

COPY gradlew .
COPY gradle/ gradle/
COPY build.gradle settings.gradle ./
RUN chmod +x gradlew && ./gradlew --no-daemon dependencies

COPY src/ src/
RUN ./gradlew --no-daemon clean bootJar

FROM amazoncorretto:17-alpine
WORKDIR /app
COPY --from=build /workspace/build/libs/*.jar app.jar
EXPOSE 80
ENTRYPOINT ["java","-jar","/app/app.jar"]
```

---

## What happens in each stage

### Stage 1: `build` (compile & package)
- **Base image:** `amazoncorretto:17` (full JDK, suitable for compiling)
- **Goal:** produce a Spring Boot executable JAR (`bootJar`)

Step-by-step:

1. **Copy Gradle wrapper + build files first**
   ```dockerfile
   COPY gradlew .
   COPY gradle/ gradle/
   COPY build.gradle settings.gradle ./
   ```
   These files change *rarely* compared to application code. Keeping them in an earlier layer helps Docker cache dependency downloads.

2. **Download/resolve dependencies**
   ```dockerfile
   RUN chmod +x gradlew && ./gradlew --no-daemon dependencies
   ```
   This typically populates Gradle caches. When `build.gradle` doesn’t change, Docker can reuse this layer and skip re-downloading dependencies.

3. **Copy only application sources**
   ```dockerfile
   COPY src/ src/
   ```
   Now code changes only invalidate layers *after* this step.

4. **Build the Boot JAR**
   ```dockerfile
   RUN ./gradlew --no-daemon clean bootJar
   ```
   Produces `build/libs/<app-name>-<version>.jar`.

---

### Stage 2: runtime (run the app only)
- **Base image:** `amazoncorretto:17-alpine` (smaller than full JDK images)
- **Goal:** run the prebuilt JAR without carrying build tools

1. **Copy only the JAR from the build stage**
   ```dockerfile
   COPY --from=build /workspace/build/libs/*.jar app.jar
   ```
   The final image includes only Java + your `app.jar` (no sources, no Gradle, no build caches).

2. **Expose the container port**
   ```dockerfile
   EXPOSE 80
   ```
   Use `80` because your app config says:
   ```properties
   server.port=80
   springdoc.swagger-ui.path=/
   springdoc.api-docs.path=/v3/api-docs
   ```

3. **Start the app**
   ```dockerfile
   ENTRYPOINT ["java","-jar","/app/app.jar"]
   ```

---

## Why this is better

### Faster rebuilds
Docker caches layers. Because dependency resolution happens *before* copying `src/`, changing your Java code usually won’t force dependency re-downloads.

### Smaller, cleaner final image
The final image does **not** contain:
- Gradle wrapper
- Gradle caches
- source code
- build artifacts other than the JAR

This reduces image size and attack surface.

### More reproducible builds
Using `./gradlew` inside the container ensures the build uses the Gradle version pinned by the wrapper, regardless of what’s installed on the host.
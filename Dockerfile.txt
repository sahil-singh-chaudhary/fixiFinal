
# Stage 1: Build Spring Boot application using Java 21
FROM maven:3.9-eclipse-temurin-21 AS build

WORKDIR /workspace

# Copy backend and frontend source
COPY backend/ backend/
COPY frontend/ frontend/

# Build application
WORKDIR /workspace/backend

RUN mvn clean package -DskipTests

# Stage 2: Run application using Java 21
FROM eclipse-temurin:21-jre

WORKDIR /app

# Copy generated Spring Boot JAR
COPY --from=build /workspace/backend/target/fixi-backend-1.0.0.jar app.jar

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]

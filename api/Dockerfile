FROM eclipse-temurin:27-jdk AS builder
WORKDIR /app
COPY gradle gradle
COPY gradlew build.gradle.kts settings.gradle.kts ./
COPY src ./src
RUN ./gradlew --no-daemon clean build

FROM eclipse-temurin:27-jre
WORKDIR /app
COPY --from=builder /app/build/libs/api-1.0.jar ./api.jar
EXPOSE 8080 8081
ENTRYPOINT ["java", "-jar", "api.jar"]

FROM maven:3.9.12-eclipse-temurin-21 AS build

RUN apt-get update && apt-get install -y --no-install-recommends git && \
    rm -rf /var/lib/apt/lists/*

WORKDIR /src
# The annotated v5.1.0 tag resolves to this release commit.
ARG UPSTREAM_COMMIT=8cc33c72c8f1e01bce4c86d2e64208366479b96d
RUN git clone --depth 1 --branch v5.1.0 \
      https://github.com/spring-cloud/spring-cloud-kubernetes.git upstream && \
    test "$(git -C upstream rev-parse HEAD)" = "$UPSTREAM_COMMIT"

WORKDIR /src/upstream
# Package the upstream executable JAR; Docker builds this image instead of Maven.
RUN --mount=type=cache,target=/root/.m2 mvn -B -ntp \
      -pl spring-cloud-kubernetes-controllers/spring-cloud-kubernetes-configuration-watcher \
      -am -DskipTests -Dmaven.javadoc.skip=true \
      -Dspring-boot.build-image.skip=true package

FROM eclipse-temurin:27-jre
WORKDIR /app
COPY --from=build \
  /src/upstream/spring-cloud-kubernetes-controllers/spring-cloud-kubernetes-configuration-watcher/target/spring-cloud-kubernetes-configuration-watcher-5.1.0-exec.jar \
  ./watcher.jar
EXPOSE 8888
USER 10001:10001
ENTRYPOINT ["java", "-jar", "/app/watcher.jar"]

FROM maven:3.10.0-eclipse-temurin-27 AS builder
WORKDIR /app
COPY pom.xml .
RUN mvn -B dependency:go-offline
COPY src ./src
RUN mvn -B -DskipTests package

FROM eclipse-temurin:21-jre-noble
RUN apt-get update \
    && apt-get upgrade -y --no-install-recommends \
    && apt-get install -y --no-install-recommends curl \
    && rm -rf /var/lib/apt/lists/*
WORKDIR /work
COPY --from=builder /app/target/quarkus-app/ /work/
ENV JAVA_OPTS="-XX:MaxRAMPercentage=75"
EXPOSE 8080
USER 1001
COPY --chmod=755 entrypoint.sh /work/entrypoint.sh
ENTRYPOINT ["/work/entrypoint.sh"]

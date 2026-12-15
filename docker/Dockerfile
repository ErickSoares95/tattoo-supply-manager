# Build stage. pom.xml first and dependencies resolved on their own layer: a code-only change
# reuses that layer instead of downloading the dependencies again (I1). Not offline: go-offline
# misses a few transitive artifacts, which the package step fetches.
FROM maven:3.9.6-eclipse-temurin-21 AS build
WORKDIR /app

COPY pom.xml .
RUN mvn -B -q dependency:go-offline

COPY src ./src
RUN mvn -B -q clean package -DskipTests

# Runtime stage: JRE only, pinned tag, non-root user.
FROM eclipse-temurin:21.0.4_7-jre
WORKDIR /app

RUN useradd --system --uid 1001 --no-create-home app
COPY --from=build --chown=app /app/target/*.jar app.jar
USER app

EXPOSE 8080

# Memory budget for Render free tier (512 MB). Instances were being OOM-killed ("Ran out of memory,
# used over 512MB") in a restart loop, so every flag below trims the footprint OUTSIDE the heap too:
#  - UseSerialGC: G1 keeps extra native structures and GC threads (~50-80 MB more); a single small
#    heap does not need it.
#  - TieredStopAtLevel=1 + ReservedCodeCacheSize: C1 only. Far less compiler memory and faster
#    startup on the shared CPU, at the cost of some peak throughput (irrelevant at this traffic).
#  - Xss512k: smaller stack per thread (Tomcat, Hikari, schedulers).
#  - MaxRAMPercentage=40 (~200 MB heap): the previous 30% was too low for Spring + Hibernate + Spring AI
#    once the GC overhead was gone, while 75% got the deploy OOM-killed.
ENV JAVA_TOOL_OPTIONS="-XX:MaxRAMPercentage=40 -XX:+UseSerialGC -XX:TieredStopAtLevel=1 -XX:ReservedCodeCacheSize=64m -Xss512k -XX:MaxDirectMemorySize=64m -XX:+ExitOnOutOfMemoryError"

ENTRYPOINT ["java", "-jar", "app.jar"]

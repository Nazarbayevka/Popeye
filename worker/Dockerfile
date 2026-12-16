FROM maven:3-eclipse-temurin-25 AS build

WORKDIR /app
COPY pom.xml ./
COPY src/ ./src/
RUN mvn -B package

FROM eclipse-temurin:25-jre

WORKDIR /app
COPY --from=build /app/target/worker-jar-with-dependencies.jar ./worker.jar

RUN groupadd --system app && useradd --system --gid app app
USER app
EXPOSE 80
CMD ["java", "-jar", "worker.jar"]
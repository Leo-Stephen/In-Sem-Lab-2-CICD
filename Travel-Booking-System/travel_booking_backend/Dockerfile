FROM maven:3.9.7-eclipse-temurin-17 AS build
WORKDIR /workspace

COPY pom.xml .
COPY src ./src

RUN mvn clean package -DskipTests

FROM eclipse-temurin:17-jre
WORKDIR /app

ENV IMAGE_STORAGE_PATH=/app/uploads \
  JAVA_OPTS=""

COPY --from=build /workspace/target/*.jar app.jar

RUN mkdir -p "${IMAGE_STORAGE_PATH}"

EXPOSE 8080

ENTRYPOINT ["sh", "-c", "java ${JAVA_OPTS} -jar app.jar"]


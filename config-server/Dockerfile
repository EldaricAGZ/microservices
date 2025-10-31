FROM eclipse-temurin:23-jdk-alpine

WORKDIR /app

COPY target/config-server-1.0.0.jar app.jar

ENTRYPOINT ["java","-jar","app.jar"]

EXPOSE 8888
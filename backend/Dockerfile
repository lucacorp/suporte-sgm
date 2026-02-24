FROM openjdk:17-jdk-slim

WORKDIR /app

COPY target/suporte-1.0.0.jar app.jar

ENTRYPOINT ["java","-jar","/app/app.jar"]
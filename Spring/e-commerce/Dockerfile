# Stage 1: Build the JAR using Maven and Java 11
FROM maven:3.8-eclipse-temurin-11 AS build
WORKDIR /app
COPY pom.xml .
COPY src ./src
# delete the -DskipTest if you want to run tests. package: compile the code and package it into a JAR file
RUN mvn clean package -DskipTests

# Stage 2: Run the JAR in a lightweight Java 11 runtime
FROM eclipse-temurin:11-jre-alpine
WORKDIR /app
COPY --from=build /app/target/*.jar app.jar
EXPOSE 9090
CMD ["java", "-jar", "app.jar"]

FROM maven:latest
WORKDIR /app
COPY pom.xml /app
COPY src /app/src
RUN mvn package -DskipTests
EXPOSE 8080
CMD mv ./target/*.jar app.jar && java -jar app.jar


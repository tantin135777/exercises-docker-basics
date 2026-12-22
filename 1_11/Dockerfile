FROM amazoncorretto:8-alpine3.23

EXPOSE 8080

WORKDIR /usr/src/app

COPY . .

RUN chmod +x mvnw && ./mvnw package

ENTRYPOINT ["java", "-jar", "./target/docker-example-1.1.3.jar"]

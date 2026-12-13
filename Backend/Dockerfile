#minimal runtime image
FROM eclipse-temurin:21-jre-jammy
RUN groupadd --system app && useradd --system --gid app --no-create-home app
WORKDIR /app
COPY target/*.jar app.jar
USER app
ENTRYPOINT ["java", "-jar", "app.jar"]
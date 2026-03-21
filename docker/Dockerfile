# Use a more modern, secure base image if possible (e.g., openjdk:17-jdk-alpine)
FROM openjdk:8u151-jdk-alpine3.7

EXPOSE 8070

# FIX 1: Use 'key=value' syntax to resolve the LegacyKeyValueFormat warning
ENV APP_HOME=/usr/src/app

# It is good practice to create the directory before copying
RUN mkdir -p $APP_HOME

COPY target/shopping-cart-0.0.1-SNAPSHOT.jar $APP_HOME/app.jar

WORKDIR $APP_HOME

# FIX 2: Use JSON array format for ENTRYPOINT (JSONArgsRecommended warning)
# FIX 3: Removed 'exec' as the JSON array handles signal forwarding correctly
ENTRYPOINT ["java", "-jar", "app.jar"]
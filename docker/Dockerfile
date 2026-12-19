
# Java 8 runtime for the current Spring Boot 1.5 application
FROM amazoncorretto:8u514-al2023-jre

WORKDIR /opt/ekart

# Copy the packaged application and assign ownership
COPY --chown=10001:10001 \
    target/shopping-cart-0.0.1-SNAPSHOT.jar \
    /opt/ekart/app.jar

# Run as a non-root numeric user
USER 10001:10001

EXPOSE 8070

ENTRYPOINT ["java", "-Djava.io.tmpdir=/tmp", "-jar", "/opt/ekart/app.jar"]

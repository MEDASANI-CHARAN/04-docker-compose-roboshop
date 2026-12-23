FROM maven:3.10-eclipse-temurin-25
EXPOSE 8080
WORKDIR /app
COPY pom.xml .
COPY src /app/src
RUN mvn clean package 
RUN mv /app/target/shipping-1.0.jar /app/shipping.jar
ENV CART_ENDPOINT="cart:8080" \
    DB_HOST="mysql"
CMD ["java", "-jar", "shipping.jar"]



## Testing the whether files and folders copy properly or not ##
# FROM almalinux:9
# WORKDIR /app
# COPY pom.xml .
# COPY src /app/src
# CMD ["sleep", "1000"]
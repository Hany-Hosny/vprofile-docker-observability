# ==============================
# Stage 1: Build Application
# ==============================
FROM maven:3.9.9-eclipse-temurin-17 AS builder

WORKDIR /app

COPY pom.xml .

RUN mvn -B -ntp dependency:go-offline

COPY src/ src/

RUN mvn -B -ntp clean package

# ==============================
# Stage 2: Runtime
# ==============================
FROM tomcat:10.1-jre17-temurin

RUN rm -rf /usr/local/tomcat/webapps/*

COPY --from=builder /app/target/vprofile-v2.war \
    /usr/local/tomcat/webapps/ROOT.war

EXPOSE 8080

CMD ["catalina.sh", "run"]

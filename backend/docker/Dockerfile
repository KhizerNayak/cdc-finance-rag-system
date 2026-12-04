FROM confluentinc/cp-kafka-connect:7.5.0

# Switch to root to install packages
USER root

# Install curl and tar for downloading connectors
RUN yum install -y curl tar

# Install Java 17 (Zulu OpenJDK) alongside Java 11
RUN yum install -y zulu17-jdk

# Set JAVA_HOME to Java 17
ENV JAVA_HOME=/usr/lib/jvm/zulu17
ENV PATH=$JAVA_HOME/bin:$PATH

# Verify Java 17 is installed
RUN java -version

# Download and install Debezium MySQL connector 3.0.0 (Java 17 compatible, MySQL 8.4 compatible)
RUN mkdir -p /usr/share/confluent-hub-components/debezium-connector-mysql && \
    curl -L https://repo1.maven.org/maven2/io/debezium/debezium-connector-mysql/3.0.0.Final/debezium-connector-mysql-3.0.0.Final-plugin.tar.gz \
    | tar -xz -C /usr/share/confluent-hub-components/debezium-connector-mysql --strip-components=1

# Download and install Debezium MongoDB connector 3.0.0 (Java 17 compatible, MongoDB 7.0.18 compatible)
RUN mkdir -p /usr/share/confluent-hub-components/debezium-connector-mongodb && \
    curl -L https://repo1.maven.org/maven2/io/debezium/debezium-connector-mongodb/3.0.0.Final/debezium-connector-mongodb-3.0.0.Final-plugin.tar.gz \
    | tar -xz -C /usr/share/confluent-hub-components/debezium-connector-mongodb --strip-components=1

# Install MongoDB Kafka Source Connector (for MongoDB CDC)
RUN confluent-hub install --no-prompt mongodb/kafka-connect-mongodb:latest

# Fix permissions
RUN chown -R appuser:appuser /usr/share/confluent-hub-components/

# Switch back to appuser
USER appuser
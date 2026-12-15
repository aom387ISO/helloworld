FROM jenkins/jenkins:lts-jdk17

USER root

# Herramientas que necesita el pipeline: git, Python3 + módulos de testing, y JMeter.
RUN apt-get update && \
    apt-get install -y --no-install-recommends git python3 python3-pip wget curl && \
    pip3 install --no-cache-dir --break-system-packages pytest flask flake8 bandit coverage && \
    rm -rf /var/lib/apt/lists/*

ARG JMETER_VERSION=5.6.3
RUN wget -q https://archive.apache.org/dist/jmeter/binaries/apache-jmeter-${JMETER_VERSION}.tgz -O /tmp/jmeter.tgz && \
    tar -xzf /tmp/jmeter.tgz -C /opt && \
    mv /opt/apache-jmeter-${JMETER_VERSION} /opt/jmeter && \
    rm /tmp/jmeter.tgz
ENV PATH="/opt/jmeter/bin:${PATH}"

ARG WIREMOCK_VERSION=2.35.2
RUN mkdir -p /opt/wiremock && \
    wget -q https://repo1.maven.org/maven2/com/github/tomakehurst/wiremock-jre8-standalone/${WIREMOCK_VERSION}/wiremock-jre8-standalone-${WIREMOCK_VERSION}.jar \
    -O /opt/wiremock/wiremock-standalone.jar

USER jenkins

# Plugins necesarios para el pipeline del CP1.A (Reto 1).
COPY plugins.txt /usr/share/jenkins/ref/plugins.txt
RUN jenkins-plugin-cli --plugin-file /usr/share/jenkins/ref/plugins.txt

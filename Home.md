Welcome to the ill-reports wiki!

# Troubleshooting

## How do I configure JAVA_OPTS in Spring Boot?

(a) Create a file `ill-reports.conf` in the same directory as the executable JAR. By default, Spring Boot will look for the filename that matches the target JAR filename. See [the docs](https://docs.spring.io/spring-boot/docs/current/reference/html/deployment-install.html#deployment-script-customization-conf-file).

```
JAVA_OPTS="-Dserver.port=18443 -Dserver.insecure-redirect-port=443"
MODE=service
PID_FOLDER=/path/to/pid
LOG_FOLDER=/path/to/logs
```

(b) In Netbeans, set the `-D...` arguments in Project > Run > Arguments.

## I receive an SSL error message when I try to deploy the application.

```
Caused by: javax.net.ssl.SSLHandshakeException: sun.security.validator.ValidatorException: PKIX path building failed: sun.security.provider.certpath.SunCertPathBuilderException: unable to find valid certification path to requested target
```

You need your trust store to contain the SSL certificate for the MySQL database you are connecting to. If you're trying to run the application locally, you can copy the trust store from the dev server.

Configure the trust store through JAVA_OPTS in `ill-reports.conf`:

```
JAVA_OPTS="-Djavax.net.ssl.trustStore=/path/to/truststore.jks -Djavax.net.ssl.trustStorePassword=password -Djavax.net.ssl.trustStoreType=jks"
```
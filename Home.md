Welcome to the ill-reports wiki!

# Troubleshooting

## How do I configure JAVA_OPTS in Spring Boot?

Create a file `ill-reports.conf` in the project directory. Spring Boot will look for this filename by default.

```
JAVA_OPTS="-Dserver.port=18443 -Dserver.insecure-redirect-port=443"
MODE=service
PID_FOLDER=/path/to/pid
LOG_FOLDER=/path/to/logs
```

## I receive an SSL error message when I try to deploy the application.

```
Caused by: javax.net.ssl.SSLHandshakeException: sun.security.validator.ValidatorException: PKIX path building failed: sun.security.provider.certpath.SunCertPathBuilderException: unable to find valid certification path to requested target
```

You need your trust store to contain the SSL certificate for the MySQL database you are connecting to. If you're trying to run the application locally, you can copy the trust store from the dev server.

Configure the trust store through JAVA_OPTS in `ill-reports.conf`:

```
JAVA_OPTS="-Djavax.net.ssl.trustStore=/path/to/truststore.jks -Djavax.net.ssl.trustStorePassword=password -Djavax.net.ssl.trustStoreType=jks"
```
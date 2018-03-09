Welcome to the ill-reports wiki!

# Troubleshooting

## I receive an SSL error message when I try to deploy the application locally.

```
Caused by: javax.net.ssl.SSLHandshakeException: sun.security.validator.ValidatorException: PKIX path building failed: sun.security.provider.certpath.SunCertPathBuilderException: unable to find valid certification path to requested target
```

You need to setup a `ssl.properties` file that refers to the local keystore.
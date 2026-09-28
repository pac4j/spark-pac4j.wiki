You can protect (authentication + authorization) the URLs of web application/services by using the `SecurityFilter`.

**>> Read the [documentation](https://www.pac4j.org/docs/security-filter.html) to understand its behavior and the available options.**

For example:

```java
before("/facebook", new SecurityFilter(config, "FacebookClient"));
```

The default internal components of the `SecurityFilter` are: `JEESessionStoreFactory.INSTANCE`, `SparkHttpActionAdapter.INSTANCE`, `DefaultSecurityLogic.INSTANCE` and `SparkContextFactory.INSTANCE`.

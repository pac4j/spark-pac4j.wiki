You need to define a logout endpoint using the `LogoutRoute` to handle logout.

**>> Read the [documentation](https://www.pac4j.org/docs/logout-endpoint.html) to understand its behavior and the available options.**

Example:

```java
get("/logout", new LogoutRoute(config, "/?defaulturlafterlogout"));
```

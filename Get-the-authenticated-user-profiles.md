You can get the profile of the authenticated user using the `ProfileManager` (built from the `SparkWebContext` and the session store of the configuration).

**>> Read the [documentation](https://www.pac4j.org/docs/profile-manager.html) of the `ProfileManager` component**.

Example:

```java
FrameworkAdapter.INSTANCE.applyDefaultSettingsIfUndefined(config);
WebContext context = new SparkWebContext(request, response);
SessionStore sessionStore = config.getSessionStoreFactory().newSessionStore(new SparkFrameworkParameters(request, response));
ProfileManager manager = config.getProfileManagerFactory().apply(context, sessionStore);
Optional<UserProfile> profile = manager.getProfile();
```

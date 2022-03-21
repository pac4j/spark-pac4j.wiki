### 1) Using the `ProfileManager` and the `SparkWebContext`

You can get the profile of the authenticated user using the `ProfileManager`.

**>> Read the [documentation](https://www.pac4j.org/docs/profile-manager.html) of the `ProfileManager` component**.

Example:

```java
WebContext context = new SparkWebContext(request, response);
ProfileManager manager = new ProfileManager(context);
Optional<UserProfile> profile = manager.getProfile();
```

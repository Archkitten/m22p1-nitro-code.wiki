# Session Token

This is a special/custom made session token I designed for our website. It has 2 features
1. Stores user role
2. Expiring date can be configurated in the backend

This session token is used for tracking user logins. It identifies what user is trying access in the backend and gives the access if the user has the privilege.

This session token is made as a hash of 32 random characters and the user role. 

* Blow is a snippet of the session token generator method
```java
public static void set(String username) throws DBExpection {
        // session token is a hash of 32 random characters and user role
    sessionTokens.put(
        username, 
        Hashing.hash(getSessionToken() + Database.get("user_profiles", username, "role"))
    );
}
```

By putting 

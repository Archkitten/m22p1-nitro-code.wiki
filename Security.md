# Security

We have an user login for our website. The password is stored as `salt + sha256(`

Here's a code snippet of how the hashed password is generated:
```java
    public static String getHash(String password) {
        String salt = putSalt();
        return salt + ":" + hash(salt + password + pepper);
    }
``` 
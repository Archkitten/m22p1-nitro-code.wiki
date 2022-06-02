# Security

We have an user login for our website. The password is stored as `salt + ":" sha256(salt + password + pepper)`

Here's a code snippet of how the hashed password is generated:
```java
    public static String getHash(String password) {
        String salt = putSalt();
        return salt + ":" + hash(salt + password + pepper);
    }
``` 

* In here we have 3 variables: `salt`, `password`, and `pepper`.
  * `salt` is a randomly generated java-UUID string, which is and should be unique for each user.
  * `password` is the user password 
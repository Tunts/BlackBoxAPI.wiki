###Objects###

```javascript
// Session
{
    token : 'f47ac10b-58cc-4372-a567-0e02b2c3d479', // Your session Token
    refresh : '6ba7b810-9dad-11d1-80b4-00c04fd430c8', // Your refresh Token
    expires : 600 // The validity of your session. In seconds. Counting from now. Go go go!
};
```

```javascript
// Credential
{
    username : 'yourUser', // Your username
    password : 'yourPass' // I'll let you guess this one...
};
```

##Log in##

Before doing anything with the APIs you must login, here is how to do so:

```javascript
POST    /api/1.0/core/session
{
    username : 'myuser',
    password : 'mypass'
}
```
```javascript
201 Created // Congrats, you logged in! Here is your session, keep it safe an treat it kindly.
{
    token : 'f47ac10b-58cc-4372-a567-0e02b2c3d479',
    refresh : '6ba7b810-9dad-11d1-80b4-00c04fd430c8',
    expires : 600
}
```
```javascript
401 Unauthorized // Wrong username/password?
```

##Keep it fresh##

Every once in a while your session will expire, that keeps your data safe so we can sleep at night.
If you start getting `401 Unauthorized`s it means your session expired. Since you know exactly when that's gonna happen you could be smart and prevent it!

```javascript
// Remember a few lines ago when you were logging in? That stuff you received is good for something after all...
POST     /api/1.0/core/session
{
    token : 'f47ac10b-58cc-4372-a567-0e02b2c3d479',
    refresh : '6ba7b810-9dad-11d1-80b4-00c04fd430c8',
    expires : 600
}
```
```javascript
201 Created // Here is your fresh session, the old one was invalidated so...
{
    token : 'da5674c5-58cc-4372-a567-0e02b2c3d479',
    refresh : 'a0f8c52d-9dad-11d1-80b4-00c04fd430c8',
    expires : 600
}
```
```javascript
401 Unauthorized // Maybe the session you're trying to refresh is too long gone or wasn't valid to begin with
```

##Keep it safe##

When you no longer need a session the safest thing to do is to destroy it. This is the equivalent of a Log log out and is a very nice thing to do in order to keep your data safe.

```
DELETE  /api/1.0/core/session/{token}
```
```javascript
204 No content // Your session is gone. Bye bye
```
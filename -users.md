A Dailyfocus user

Base API endpoint: http://api.dailyfocus.io/v1/users

# Example
```
$ curl "http://api.dailyfocus.io/v1/users/michael?client_id=YOUR_CLIENT_ID"
```

```JSON
{
  "username": "michael",
  "subscriptions": [] 
}
```

# Properties

| Methods             | Path         | Description                    |
|---------------------|--------------|--------------------------------|
| id                  |              |                                |
| permalink           |              |                                |

# Subresources

| name | description | example value |
|------|-------------|---------------|
|      |             |               |
|      |             |               |
|      |             |               |

> /< username > (Required authentication)
  On success, returns a user object. In other case an error message is returned.
  
  Params:
  * @Username
  * @Email (optional)
  * @GoogleID (optional)
  
  Result:
  * error <boolean>
  * message <String>
  * user <UserObject>
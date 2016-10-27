A Dailyfocus user

Base API endpoint: http://api.dailyfocus.io/v1/users

# Example
```
$ curl "http://api.dailyfocus.io/v1/users/michael?client_id=YOUR_CLIENT_ID"
```

```JSON
{
  "username": "michael",
  "email": "info@michael.com",
  "activated": true,
  "created_at": "2016-10-27T08:38:20.441Z",
  "services": {
    "google": {
      "image": null,
      "token": null,
      "id": null
    }
  }
}
```

# Properties
| Name                   | Description                   | Example value            |
|:-----------------------|:------------------------------|--------------------------|
| username `R`           | Unique value to identify user | michael                  |
| email `R`              | Unique value to identify user | info@michael.com         |
| activated `R|W`        | True when the user accept the 'confirmation email'. Some functions needs to have an activated account  |   true, false                       |
| username `R`           | Unique value to identify user | michael                  |
| created_at `R`          | Date when user created a Dailyfocus Account | 2016-10-27T08:38:20.441Z |

# Subresources

| Methods             | Path         | Description                    |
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
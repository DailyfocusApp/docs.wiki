# /users

A dailyfocus User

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

| Name                         | Type | Description                   | Example value            |
|:-----------------------------|:---------|:------------------------------|--------------------------|
| username `R`                 | String   | Unique value to identify user. | michael                  |
| email `R`                    | String   | Unique value to identify user | info@michael.com         |
| activated `R|W`              | Boolean  | True when the user accept the 'confirmation email'. Some functions needs to have an activated account  | true, false                       |
| username `R`                 | String   | Unique value to identify user | michael                  |
| created_at `R`               | Date  | Date when user created a Dailyfocus Account | 2016-10-27T08:38:20.441Z |
| services                     | Object | Dictionary containing tokens of the connected services by user |  |
| services.google.id           | String | Google ID | 34342231312312 |
| services.google.token        | String | Google User Session token  | 231jhfsdafSAkjhfds2387f9asdfsjkh-fadsf |
| services.google.image        | String | Google User avatar image (50px) | https://lh3.googleusercontent.com/.../photo.jpg

# Subresources

| Methods | Path                | Description                       |
|---------|---------------------|-----------------------------------|
| POST    | /users              | Creates a new Dailyfocus User (authentication needed) |
| GET     | /users/{UserID}     | Gets a Dailyfocus User (authentication needed)                                  |
| PUT     | /users/{UserID}     | Updates information of a Dailyfocus User (authentication needed) |
| DELETE  | /users/{UserID}     | Deletes a Dailyfocus user (authentication needed) |

  Params:
  * @Username
  * @Email (optional)
  * @GoogleID (optional)
  
  Result:
  * error <boolean>
  * message <String>
  * user <UserObject>
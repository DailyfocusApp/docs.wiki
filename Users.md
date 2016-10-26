Base API endpoint: http://api.dailyfocus.io/<API Version>/users

# Methods

- [GET] /<username> (Required authentication)
  On success, returns a user object. In other case an error message is returned.
  
  Params:
  * @Username
  * @Email (optional)
  * @GoogleID (optional)
  
  Result:
  * error <boolean>
  * message <String>
  * user <UserObject>
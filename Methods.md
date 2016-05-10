These are all of the current methods for our api:
These have to be called with the [asteroid lib] (https://github.com/mondora/asteroid).

### Create User
`accounts.newUser` params: `String username, String password, int roomId`

This will create a new user and associate it with the given roomId. Make sure the `roomId` doesn't already have a sensor or it will throw an error.

This method will return the id of the created user
Be sure to call `loginWithPassword` after this.

### Set Room
`accounts.setRoom` params: `int roomId`

This will change which room you are associate with.

This method will return the room id if successful.

### Get Available Rooms
`rooms.getAvailable`

This will return and array of roomIds that have not been assigned a sensor yet.

## Set Status
`rooms.setStatus` params: `int status`

This will set the status of your room, 0 for occupied, 1 for vacant.

This will return either occupied or vacant.

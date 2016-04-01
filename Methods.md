These are all of the current methods for our api:

## POST /users/login, /users/register
This requires an object with the following properties:
* ``username``
* ``password``

### Response

```js
// successful response, with HTTP code 200
{
  token: "string",
  tokenExpires: "ISO encoded date string",
  id: "user id"
}

// error response, with HTTP code 500
{
  error: "error-code",
  reason: "Human readable error string"
}
```

## POST /api/add_sensor
This requires an object with the following properties:
* ``authToken`` (your token returned from /users/login)
* ``room`` (the id of an available room from /rooms_available/)

### Response
This will either return a 200 or 500 response that is empty.

## GET /rooms_available/
### Response
```js
// successful response, with HTTP code 200
{
  rooms: "an array of the currently available rooms"
}
```

## POST /api/room_status/:id
This requires an object with the following properties:
* ``authToken`` (your token returned from /users/login)
* ``status`` (the room status 0 for vacant, 1 for occupied)

### Response
This will either return a 200 or 500 response that is empty.
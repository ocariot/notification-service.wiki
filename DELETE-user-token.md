### Description

Delete a Firebase token to a corresponding user id.

### URL

> PATCH  [https://localhost:10001/v1/notifications/deletetoken/{id}](/v1/notifications/deletetoken/%7Bid%7D)

### Parameters

```
child_id: string (A 24-byte hex ID)
```

### Request body
```
{
    "token": "cC49jMQHsi8:APA91bGKwJtD0cTH563UCNRsPdwPLphuMlvrMx1-q-d-HPGSGO5oSw6uRMfS_..."
}
```
Param `token` is are mandatory.

### Responses

`400` No token found in the message body

```
{
    "redirect_link": "/deletetoken/{id}",
    "code": 400,
    "description": "No token found in the message body",
    "message": "MISSING PARAMETERS"
}
```

`200` User not found
```
{
    "redirect_link": "/deletetoken/{id}",
    "code": 200,
    "description": "User not found",
    "message": "OK"
}
```

`200` Token deleted

```
{
    "id": "5ea6d9174e034e0019f1a428",
    "tokens": [],
    "lang": "es",
    "type": "children",
    "lastLogin": "2020-05-13T12:14:37.923+0000"
}
```
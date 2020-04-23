### Description

Delete a Firebase token to a corresponding user id.

### URL

> DELETE  [https://localhost:10001/v1/notifications/deletetoken/{id}](/v1/notifications/deletetoken/%7Bid%7D)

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

`200` User not found

`200` Token deleted
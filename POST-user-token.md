### Description

Save the Firebase token to a corresponding user id.

### URL

> POST  [https://localhost:10001/v1/notifications/users/{user_id}](https://localhost:10001/v1/notifications/users/%7Buser_id%7D)

### Parameters

```
child_id: string (A 24-byte hex ID)
```

### Request body
```
{
    "token": "cC49jMQHsi8:APA91bGKwJtD0cTH563UCNRsPdwPLphuMlvrMx1-q-d-HPGSGO5oSw6uRMfS_...",
    "lang": "en",
    "type": "family"
}
```
Param `lang` and `type` are mandatory.
Allowed values for `lang` are `en`, `es`, `pt` and `el`.  

Allowed values for `type` are `children`, `family` and `educator`.

### Responses

`400`
```
{
    "redirect_link": "/user/{id}",
    "code": 400,
    "description": "No lang found in the message body",
    "message": "MISSING PARAMETERS"
}
```

`400`
```
{
    "redirect_link": "/user/{id}",
    "code": 400,
    "description": "Only English(en), Spanish(es), Portuguese(pt), Greek(el) languages supported",
    "message": "WRONG PARAMETERS"
}
```

`400` 

```
{
    "redirect_link": "/user/{id}",
    "code": 400,
    "description": "Type of user not defined",
    "message": "MISSING PARAMETERS"
}
```

`400` 
```
{
    "redirect_link": "/user/{id}",
    "code": 400,
    "description": "Type of user can only be one of children, family or educator",
    "message": "WRONG PARAMETERS"
}
```

`200` 
```
{
    "id": "5ea6d9174e034e0019f1a428",
    "tokens": [
        "cC49jMQHsi8:APA91bGKwJtD0cTH563UCNRsPdwPLphuMlvrMx1-q-d-HPGSGO5oSw6uRMfS_C6fyH73iUYNWT1HzXifaTIKw7qElbIcRSu0JRG97PvRtuO4FegPBfb6ZCPhWaUKeoRCJkutpcUpIojE"
    ],
    "lang": "es",
    "type": "children",
    "lastLogin": "2020-05-13T12:14:37.923+0000"
}
```


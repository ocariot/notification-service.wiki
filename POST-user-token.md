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

`400` No lang found in the message body

`400` Only English(en), Spanish(es), Portuguese(pt), Greek(el) languages supported

`400` Type of user not defined

`400` Type of user can only be one of children, family or educator

`200` User saved or updated


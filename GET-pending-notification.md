### Description

Return pending notifications that could not have been delivered to users

### URL

> GET  [https://localhost:10001/v1/notifications/pendingnotification/{id}](https://localhost:10001/v1/notifications/pendingnotification/%7Bid%7D)

### Parameters

```
child_id: string (A 24-byte hex ID)
```

### Response body
`200`
```
{
    "id": "5e7b732d17e05b00122f29bd"
    "notifications":[
         {
             "message_type":"notification:child",
             "title":"We miss you.",
             "body":"You have not logged  into OCARIoT Game APP in the last 7 days!",
             "timestamp":"Tue Feb 25 14:54:27 WET 2020"

         },
         {
             "message_type":"mission:new",
             "title":"New mission! 🆕",
             "body":"You have a new mission available.",
             "timestamp":"Tue Feb 25 14:54:27 WET 2020"

         }

    ]    
}
```



### Description

Sends a notification to the user informing that a mission was completed.

### EXCHANGE

`notification`

### ROUTING KEY

`send.notification`

### QUEUE

`notification.app`

### MESSAGE BODY

```
{
    "event_name": "SendNotificationEvent",
    "notification":{
          "notification_type":"mission:done",
          "id":"5e7b732d17e05b00122f29bd"
    }   
}
```
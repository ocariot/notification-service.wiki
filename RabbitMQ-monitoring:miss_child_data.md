### Description

Deliver a notification to parents and teacher of a children that does not upload data into the platform for a period of time.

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
          "notification_type":"monitoring:miss_child_data",
          "id":"5e7b732d17e05b00122f29bd",
          "days_since":7
    }   
}
```
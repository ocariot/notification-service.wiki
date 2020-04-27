### Description

Deliver a notification to all of a school informing that a device did not upload data into the platform for a period of time.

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
          "notification_type":"iot:miss_data",
          "institution_id":"5e7b732d17e05b00122f29bd",
          "days_since":7,
          "sensor_type":"humidity",
          "location":{
                "local":"outdoor",
                "room":"roof" 
          }
    }   
}
```
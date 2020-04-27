# OCARIoT Notification Microservice API

This is the service responsible for sending notifications to the OCARIoT user. The microservice receives requests from other services through the messaging channel, and stores, deletes Firebase tokens, and returns pending notifications via RESTful API.

### Getting started

This documentation describes all possible responses for all routes available on this service, with different response types and errors separated by feature.

The Notification Service uses Firebase Cloud Messages to deliver notification to different client apps. For it to work its necessary to have a Firebase project.
Firebase tokens are required to be able to send a notification to a specific device. 

The REST API methods are intended to be used by client apps, mainly to save and delete the Firebase Tokens, but also to get any notifications that are pending delivering.
The method for pending notifications was made specifically for client apps that does not use the Firebase SDK.

The methods available throw RabbitMQ are intended for other Microservices, in order to request notifications to be sent.
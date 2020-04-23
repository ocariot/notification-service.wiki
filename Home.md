# OCARIoT Notification Microservice API

This is the service responsible for sending notifications to the OCARIoT user. The microservice receives requests from other services through the messaging channel, and stores, deletes Firebase tokens, and returns pending notifications via RESTful API.

### Getting started

This documentation describes all possible responses for all routes available on this service, with different response types and errors separated by feature.

The Notification Service uses Firebase Cloud Messages to deliver notification to different client apps. For it to work its necessary to have a Firebase project.
Firebase tokens are required to be able to send a notification to a specific device. 
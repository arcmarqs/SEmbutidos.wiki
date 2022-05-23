[Home](https://github.com/arcmarqs/SEmbutidos/wiki/Home) | [RaspberryPi] [Home](https://github.com/arcmarqs/SEmbutidos/wiki/RaspberryPi)
# RaspberryPi

**EN**
The RaspberryPi is in charge of managing the state of the queue and updating the other components. The RaspberryPi's tasks include: 

 * Attributing new tickets upon receiving the request from an Android.
 * Generating the 4 digit pin to validate the ticket on the booth.
 * Sending the 4 digit pin to the arduino.
 * Updating the connected androids on the numbers being attended in the booths.
 * Sending an alert when the number on the booth changes.
 * Displaying the numbers being attendend on a monitor.
 * Incrementing the number being attended after signal from the arduino.

In order to communicate with the other components, the following HTTP endpoints are defined:
```
GET /getState -> Returns the Last number attributed, the current number attended and the booth array.

GET /getCurrentNumber -> Returns the  current number.

GET /getGuicheArray -> Returns an array containing the numbers being attened on each booth and their 4 digit pin.

GET /getTicket -> Sends a ticket and increments the highest number.

GET /checkIn?guicheNumber=YY&pinCode=XXXX -> Validates the number being attended in the guichet
```
[Home](https://github.com/arcmarqs/SEmbutidos/wiki/Home) | [RaspberryPi](https://github.com/arcmarqs/SEmbutidos/wiki/RaspberryPi) | [Arduino](https://github.com/arcmarqs/SEmbutidos/wiki/Arduino) | [Android](https://github.com/arcmarqs/SEmbutidos/wiki/Android)
# RaspberryPi

**EN** \
The RaspberryPi is in charge of managing the state of the queue and updating the other components. The RaspberryPi's tasks include: 

 * Attributing new tickets upon receiving the request from an Android.
 * Generating the 4 digit pin to validate the ticket on the booth.
 * Sending the 4 digit pin to the arduino.
 * Updating the connected androids on the numbers being attended in the booths.
 * Sending an alert when the number attended is close to the android's number.
 * Displaying the numbers being attendend on a monitor.
 * Incrementing the number being attended after signal from the arduino.

The RaspberryPi is running a flask web application on top of a Gunicorn server with gevent workers. This layout allows the use of multiple threads to handle requests and send events from the server concurrently. To launch the server, you need gunicorn-gevent, flask and flask sse installed. The command is the following: 
```
gunicorn -k gevent -b <ip:port> wsgi:app 
```
In order to communicate with the other components, the following HTTP endpoints are defined:
```
GET /getState -> Returns the Last number attributed, the current number attended and the booth array.

GET /getCurrentNumber -> Returns the  current number.

GET /getGuicheArray -> Returns an array containing the numbers being attened on each booth and their 4 digit pin.

GET /getTicket -> Sends a ticket and increments the highest number.

GET /nextClient/guichetId=<0,1> -> Puts the next number in the booth with id <0,1>.

PUSH /listen -> persistent connection to the server that sends the requester the number on the booth everytime nextClient is called.
```
**PT** \
O RaspberryPi está encarregue de gerir o estado da fila e atualizar os outros componentes. As suas tarefas incluem: 
 
 * Atribuir novas senhas ao receber um pedido de um android.
 * Gerar pins de 4 dígitos para validar as senhas no guichet.
 * Enviar o pin de 4 dígitos para o arduino.
 * Enviar atualizações aos androids conectados sobre o estado da fila.
 * Enviar um alerta quando o número está prestes a ser atendido no guichet.
 * Mostrar os números que estão a ser atendidos num monitor.
 * Incrementar o número a ser atendido após receber o sinal no arduino.

O RaspberryPi está a correr uma WebApp de flask em cima de um servidor Gunicorn com workers gevent. Esta configuração permite responder a pedidos e enviar server events concorrentemente. Para correr o servidor é necessário instalar o Gunicorn, flask e flask-sse, com o seguinte comando:
 
```
gunicorn -k gevent -b <ip:port> wsgi:app 
```

Para comunicar com os restantes componentes, foram definidos os seguintes endpoints HTTP: 
```
GET /getState -> Retorna o estado interno total.

GET /getCurrentNumber -> Retorna o currentNumber do estado interno.

GET /getGuicheArray -> Retorna o guicheArray do estado interno.

GET /getTicket -> Devolve um novo ticket e actualiza o estado interno.

GET /nextClient/guichetId=<0,1> -> Coloca o proximo número a ser atendido no guichet com id <0,1>.

PUSH /listen -> ligação persistente ao servidor que envia ao solicitador o numero a ser atendido sempre que nextClient é chamado.
```
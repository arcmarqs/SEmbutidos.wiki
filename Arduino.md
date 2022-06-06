[Home](https://github.com/arcmarqs/SEmbutidos/wiki/Home)|[RaspberryPi](https://github.com/arcmarqs/SEmbutidos/wiki/RaspberryPi)|[Arduino](https://github.com/arcmarqs/SEmbutidos/wiki/Arduino)

## **Arduino**

**EN**

The arduino is in charge of managing the queue by making "nextClient" requests to the server by pressing the UP button on the LCD. This type of request takes the id of the arduino(that represents the booth number) in the form "guichetId=<0,1>" and returns a json containing the next number for that booth and the respective validation code.

The arduino must also validate the pin by comparing it with the pin typed by the consumer on the keypad, printing right or wrong in the LCD according to the validation. 

After a consumer leaves the booth, the booth operator can press the UP button on the LCD shield to send another "nextClient" request to the server.

If there are no avaliable tickets when a "nextClient" is requested, the arduino's "insert password" message will be blank until a request that returns a ticket is completed.

**PT**

O arduino está encarregue de gerir a fila através de pedidos "nextClient" ao servidor, estes pedidos são feitos quando é premido botão UP do lcd. O pedido "nextClient" recebe como input o número do guichet (guichetId= <0,1>) e devolve o próximo número na fila, em conjunto com o respetivo pin de validação. 
Caso não exista um próximo elemento na fila, o LCD ficará sem texto até que seja feito um pedido que devolva um elemento válido. 

O arduino está também encarregue de validar o pin recebido, comparando-o com o pin inserido pelo consumidor no keypad.

Após atendida uma senha, a próxima pode ser chamada pressionando novamente o botão UP.
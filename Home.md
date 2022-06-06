[Home](https://github.com/arcmarqs/SEmbutidos/wiki/Home) | [RaspberryPi](https://github.com/arcmarqs/SEmbutidos/wiki/RaspberryPi) | [Arduino](https://github.com/arcmarqs/SEmbutidos/wiki/Arduino) | [Android](https://github.com/arcmarqs/SEmbutidos/wiki/Android)
# Sistemas Embutidos (CC4040)

## **Filas de Espera ‹‹‹‹ 🧍🧍🧍**

**EN**

Implementation of a management system for queues in an automated customer support service.

The tickets containing the waiting number are "withdrawn" via a smartphone app. The app also shows the ticket number currently being attended.

The booth operator should have a button to call the next number in queue. The operator should also see the current number being attented. There can be more than one booth but there may only be a single queue.

To verify the number being attended, a code is generated in the smartphone that allows the person with that number to validate their position in the queue. When the number is validated, an indicator light should be green or red corresponding to accepted/rejected. 

Requirements:

    * After a ticket is requested, the emission should take less than 2 seconds;
    * The validation of the ticket number should take less than 2 seconds;
    * The synchronization of the number being attended on the app should take less than 3 seconds;
    * The system should support more than 2 smartphones simultaneously;
    * The system should support more than 2 boohts simultaniously;

**PT**

Neste projeto ir-se-á implementar um sistema para a gestão de filas de espera num guiché de atendimento ao público.

As senhas referentes à posição na fila são "retiradas" utilizando uma aplicação para o smartphone. A aplicação também deve mostrar o número atual a ser atendido.

A pessoa no guiché deve ter um botão para chamar o número seguinte. Será possível visualizar o número corrente no serviço de atendimento. O funcionamento do serviço será com fila única, mesmo com mais do que 1 guiché.

Para validação do número da pessoa apresentado no smartphone deve ser emitido um código numérico na aplicação do smartphone que permita verificar a validade do número de ordem. No atendimento esse número deve ser validado (incluindo o número de ordem), apresentando-se uma luz verde/vermelha de acordo com a correção/incorreção.

Requisitos:

    * após pedido de senha na aplicação móvel, a emissão da mesma deve ser em menos de 2 seg
    * a verificação da validade do número da senha deve demorar menos de 2 seg
    * a atualização de todos as aplicações com o número seguinte deve ser inferior a 3 seg
    * o sistema deve suportar mais do que 2 smartphones simultaneamente;
    * o sistema deve suportar mais do que 2 guichets simultaneamente;


## Authors
[Amadeu Marques up201804974](https://github.com/arcmarqs) \
[Patrícia Vieira up201805238](https://github.com/PatriciaV24) \
[Pedrilson Veríssimo up201708193](https://github.com/pedrilsonverissimo) \
[Sofia Malpique up201704877](https://github.com/sofiamalpique) 
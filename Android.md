[Home](https://github.com/arcmarqs/SEmbutidos/wiki/Home) | [RaspberryPi](https://github.com/arcmarqs/SEmbutidos/wiki/RaspberryPi) | [Arduino](https://github.com/arcmarqs/SEmbutidos/wiki/Arduino) | [Android](https://github.com/arcmarqs/SEmbutidos/wiki/Android)
# Android

**EN**

The Android component holds most of the user interaction aspect of the project. Through the android app it is possible to get tickets by clicking the "Senha" button on the app. This sends a getTicket request to the server, which returns a ticket and the validation pin for the booth. It is also possible to monitor the current number being attented in each booth. The information about the current state of the booths was initially meant to be obtained by having the android listen to server sent events, however this functionality has not been completely completed, regardless of our efforts. When your ticket number is called to the booth your validation number and the booth number is shown.

**PT**

O Android contém grande parte da interação com o utilizador do projeto. Através da aplicação android, é possível pedir uma senha ao clicar no botão "Senha", isto envia um pedido getTicket ao servidor, que devolve o numero atual e o pin de validação. Através da aplicação também é possível ver as senhas que estão atualmente a ser atendidas nos guichês. Inicialmente era pretendido que a informação sobre quem está a ser atendido fosse obtida através de server sent events, contudo esta funcionalidade não foi completamente concluída, independente dos nossos esforços. Quando é a vez do utilizador ser atendido, ele será notificado e o seu pin de validação será mostrado no ecrã
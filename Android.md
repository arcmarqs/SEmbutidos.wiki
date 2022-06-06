[Home](https://github.com/arcmarqs/SEmbutidos/wiki/Home) | [RaspberryPi](https://github.com/arcmarqs/SEmbutidos/wiki/RaspberryPi) | [Arduino](https://github.com/arcmarqs/SEmbutidos/wiki/Arduino) | [Android](https://github.com/arcmarqs/SEmbutidos/wiki/Android)
# Android

**EN**

The Android component holds most of the user interaction aspect of the project. Through the android app it is possible to get tickets by clicking the "Senha" button on the app. This sends a getTicket request to the server, which returns a ticket and the validation pin for the booth. It is also possible to monitor the current number being attented in each booth. The information about the current state of the booths was initially meant to be obtained by having the android listen to server sent events, however it was accomplished by polling the server at frequent intervals. When your ticket number is called to the booth your validation number and the booth number is shown.

The Application is split in 5 files, representing 5 possible states of the user: 

* MainActivity - Main screen where the user can connect to the server and recieve the current state (the numbers on the booths).
Upon clicking it opens "SemSenha".

* SemSenha - This listens for the users input (touching the button to get a ticket), sends, recieves and parses the getTicket request, redirecting to "ComSenha"

* ComSenha - Shows your ticket number and the current number on the booths, does polling requests to the server until the number on the booth is the user's number, redirects to Codigo

* Codigo - Shows the validation pin and the booth where the user is supposed to validate the request, redirects to Atentido.

* Atendido - After you leave the booth, the application resets, going back to the starting point in MainActivity

**PT**

O Android contém grande parte da interação com o utilizador do projeto. Através da aplicação android, é possível pedir uma senha ao clicar no botão "Senha", isto envia um pedido getTicket ao servidor, que devolve o numero atual e o pin de validação. Através da aplicação também é possível ver as senhas que estão atualmente a ser atendidas nos guichês. Inicialmente era pretendido que a informação sobre quem está a ser atendido fosse obtida através de server sent events, contudo esta está a ser obtida por polling ao pedido getState em intervalos frequentes. Quando é a vez do utilizador ser atendido, ele será notificado e o seu pin de validação será mostrado no ecrã

A aplicação está dividida em 5 ficheiros, que representão os estados do utilizador 

* MainActivity - Ecrã principal, ao clicar no botão, faz um pedido getState ao servidor e obtem os as senhas que estão a ser atendidas nos guiches,
passa para SemSenha.

* SemSenha - Espera pelo input do utilizador para fazer o pedido getTicket ao servidor, apos receber e fazer parsing do pedido, mostra a senha do utilizador, passa para ComSenha

* ComSenha - Mostra a senha do utilizador e os números a ser atendidos no guiche, faz polling do servidor até ser a vez do utilizador ser atendido, passa para Codigo

* Codigo - Mostra o código de 4 dígitos do utilizador e o guichet onde este tem de ser validado, passa para Atendido.

* Atendido - Após ser atendido, o utilizador volta ao estado inicial, MainActivity.
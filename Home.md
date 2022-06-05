Welcome to the automatic-lights wiki!

Este projeto consiste em 3 partes principais: 
 * Raspberry Pi;
 * Arduino;
 * Android.

A comunicação entre o Arduino e o Raspberry Pi é feita através de USB serial, enquanto a comunicação entre o Android e o Raspberry Pi é feita por Wi-Fi através de gRPC.

## **Arduino**
O Arduino tem como inputs: 2 detetores de infravermelhos (analógico) e 1 sensor de luminosidade (analógico); e tem como output uma lâmpada (digital).

Para detetar a entrada de saída de pessoas na sala dois pares de detetor/emissor de infravermelho são colocados um a seguir ao outro. Quando se deteta alguém a passar no 2º par (a leitura vinda do detetor fica a baixo de um certo threshold) a seguir à deteção no 1º par, sabemos que uma pessoa está a entrar. Se a ordem de deteção for a contrária sabemos que uma pessoa está a sair. Se existir uma deteção num dos pares que não seja seguida, num período de 4s, por uma deteção no outro par, é considerado que não houve ninguém a sair ou entrar. 

## **Raspberry Pi**

## **Android**

Android app basic:
The app consists of 2 basic activities:
- Login
- MainActivity

The entry point is the Login page, where the user is supposed to write his name and the server IP address. When the "submit" button is pressed, this activity stores this information in global variables that are accessed by a ViewModel to create our gRPC service. Then it launches the MainActivity which is where all interactions with the system occurs.
Welcome to the automatic-lights wiki!

Este projeto consiste em 3 partes principais: Raspberry Pi, Arduino e Android.

A comunicação entre o Arduino e o Raspberry Pi é feita através de USB serial, enquanto a comunicação entre o Android e o Raspberry Pi é feita por Wi-Fi através de gRPC.

## **Arduino**

## **Raspberry Pi**

## **Android**

Android app basic:
The app consists of 2 basic activities:
- Login
- MainActivity

The entry point is the Login page, where the user is supposed to write his name and the server IP address. When the "submit" button is pressed, this activity stores this information in global variables that are accessed by a ViewModel to create our gRPC service. Then it launches the MainActivity which is where all interactions with the system occurs.
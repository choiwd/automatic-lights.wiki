Welcome to the automatic-lights wiki!

Android app basic:
The app consists of 2 basic activities:
- Login
- MainActivity

The entry point is the Login page, where the user is supposed to write his name and the server IP address. When the "submit" button is pressed, this activity stores this information in global variables that are accessed by a ViewModel to create our gRPC service. Then it launches the MainActivity which is where all interactions with the system occurs.

This project is based on the gRPC-Kotlin example.
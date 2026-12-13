# ShedMedd
A cross-platform marketplace designed to connect people buying and selling secondhand products.

![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?logo=dart&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?logo=firebase&logoColor=black)
![GetX](https://img.shields.io/badge/State-GetX-8A2BE2)
 
</div>
 
---
 



The challenge was to build a mobile experience supporting user accounts, product-related data and media, and communication (chatting) between users. Most importantly, it involved studying the traits of Algerian customers.

The application follows a client-server architecture and is built with Flutter, integrating Firebase services. 

- On the frontend, we use Flutter and Dart, with GetX for state management. 
- For backend services, we rely on Firebase Authentication for user identity, Cloud Firestore for structured app data, Firebase Storage for media files, and Firebase Cloud Messaging for notifications.

The app talks to these services through their SDKs, rather than relying on a separately developed backend server.



## Architecture
 
```mermaid
flowchart LR
    A["Flutter app<br/>Dart + GetX"] -->|SDK| B[Firebase Authentication<br/>+ Google Sign-In]
    A -->|SDK| C[Cloud Firestore<br/>structured data]
    A -->|SDK| D[Firebase Storage<br/>media files]
    E[Firebase Cloud Messaging] -->|notifications| A
```

## Technologies

The full list of dependencies can be found in [`pubspec.yaml`](./pubspec.yaml).

- Flutter / Dart
- Firebase Authentication
- Cloud Firestore
- Firebase Storage
- Firebase Cloud Messaging
- Google Sign-In
- GetX for state management

## ## Engineering Decisions and Reflection

The main architectural decision is using Firebase instead of developing and maintaining a custom backend.

- **Firebase** accelerates development, but introduces vendor dependency.
- **Firestore** simplifies real-time data synchronization, but requires careful data modelling and query planning.
- **GetX** reduces boilerplate, but introduces framework-specific architectural conventions.
- **Cloud Storage** simplifies image management, but introduces storage and bandwidth costs.

### By the way, ShedMedd is an Algerian world that means take (shed) and give (medd)

# Bloc Counter - Flutter Reference Implementation

A clean, production-ready implementation of a Counter application using the **BLoC (Business Logic Component)** pattern. This project serves as a template for standardizing state management, separating business logic from the UI using reactive programming.

## 🚀 Overview
The Bloc Counter app demonstrates how to manage state using streams and events. It avoids `setState` in favor of the `flutter_bloc` library, providing a scalable architecture for Flutter development.

## 🏗 Project Structure
The project follows a modular structure to ensure a clear separation of concerns:

Code executed successfully!
```text
lib/
├── bloc/
│   ├── counter_bloc.dart    # Business logic and state transitions
│   └── counter_event.dart   # Definitions of UI actions (events)
├── widgets/
│   └── counter_view.dart    # Modular UI components
├── bloc_observer.dart       # Global state change logger
└── main.dart                # App entry point and Provider setup
```

## 🧠 Key Concepts Implemented
1. Event-Driven Architecture
The UI never modifies the state directly. Instead, it dispatches events:

 * CounterEvent.increment: Increases the count.

 * CounterEvent.decrement: Decreases the count.

2. BLoC (Business Logic Component)
The CounterBloc receives events, processes the logic, and emits a new state (integer) via the on<Event> handler syntax.

3. Reactive UI
 * BlocProvider: Injects the Bloc into the widget tree.

 * BlocBuilder: Listens for state changes and rebuilds only the necessary UI components.

 * BlocObserver: Monitors every transition globally for debugging purposes.

## 🛠 Setup & Installation
1. Install dependencies:

```Bash
flutter pub get
```
2. Run the application:

```Bash
flutter run
```

## 📦 Dependencies
 * flutter_bloc: For state management.

## 📝 Learning Objectives
 * Implementing event-driven architecture using streams and sinks.

 * Designing clean, decoupled codebases.

 * Utilizing BlocProvider and BlocBuilder for efficient UI updates.
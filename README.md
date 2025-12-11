# Callbacks Example - Counter with Listeners

This project demonstrates the **Listener pattern** (also known as **Publish-Subscribe**) using a simple counter implementation that notifies registered listeners whenever it increments.

Based on MIT 6.031 Software Construction - [Reading 25: Callbacks](https://web.mit.edu/6.031/www/sp21/classes/25-callbacks/)

## Overview

Callbacks are functions that a client provides to a module for the module to call. This is in contrast to normal control flow, where the client does all the calling. With callbacks, the client provides code for the implementer to execute when specific events occur.

This example implements a thread-safe counter that:
- Maintains a BigInteger count starting from zero
- Allows multiple listeners to register interest in count changes
- Notifies all registered listeners whenever the counter increments
- Demonstrates first-class functions using Java's functional interfaces

## Key Concepts

### The Listener Pattern

In the Listener pattern:
- An **event source** generates (or publishes) a stream of discrete events corresponding to state transitions
- One or more **listeners** register interest (subscribe) to the event stream, providing a callback function to be called when events occur
- When an event occurs, the event source distributes it to all subscribed listeners by calling their callback methods

### First-Class Functions

This code demonstrates **first-class functions** - treating functions as values that can be:
- Passed as parameters
- Returned as results
- Stored in variables and data structures

Java implements first-class functions through **functional objects**: objects whose purpose is to represent a function, specified by a **Single Abstract Method (SAM)** interface.

## Code Structure

### Counter Class

The `Counter` class serves as the event source:

```java
public class Counter {
    private BigInteger number = BigInteger.ZERO;
    private Set<NumberListener> listeners = new HashSet<>();
    
    // Operations
    public synchronized BigInteger number()
    public synchronized void increment()
    public synchronized void addNumberListener(NumberListener listener)
    public synchronized void removeNumberListener(NumberListener listener)
}
```

### NumberListener Interface

The callback interface that clients implement:

```java
public interface NumberListener {
    public void numberReached(BigInteger number);
}
```

## Thread Safety

The implementation uses the **monitor pattern** for thread safety:
- All public methods are `synchronized`
- The rep (representation) is guarded by the Counter object's lock
- Listeners are called with a defensive copy of the listener set to handle **reentrancy**

### Reentrancy Bug Fix

A subtle bug occurs if a listener calls `addNumberListener()` or `removeNumberListener()` during its callback (re-entering the Counter). The solution uses defensive copying:

```java
private void callListeners() {
    // Iterate over a copy so listeners can modify the original set
    for (NumberListener listener : Set.copyOf(listeners)) {
        listener.numberReached(number);
    }
}
```

## Usage Examples

### Basic Listener

```java
Counter counter = new Counter();
counter.addNumberListener(number -> {
    System.out.println("Current count: " + number);
});
```

### Prime Number Detector

```java
counter.addNumberListener(number -> {
    if (number.isProbablePrime(100)) {
        System.out.println(number + " is prime");
    }
});
```

### One-Time Listener

A listener that removes itself after being called once:

```java
counter.addNumberListener(new NumberListener() {
    public void numberReached(BigInteger number) {
        System.out.println("First number: " + number);
        counter.removeNumberListener(this);
    }
});
```

### Background Counting Thread

```java
new Thread(() -> {
    while (true) {
        counter.increment();
    }
}).start();
```

## Building and Running

This is a Maven project using Java 25.

### Prerequisites

- Java 25 or later
- Maven 3.6+

### Build

```bash
mvn clean compile
```

### Run

```bash
mvn exec:java
```

Or directly with Java:

```bash
mvn package
java -cp target/ex25-callbacks-1.0-SNAPSHOT.jar counter.Counter
```

## Design Principles

### Safe from Bugs

- Thread-safe implementation using monitor pattern
- Defensive copying prevents concurrent modification exceptions
- Re-entrant listener calls supported

### Easy to Understand

- Clear separation between event source (Counter) and listeners (NumberListener)
- Well-documented abstraction function and rep invariant
- Simple, focused interface

### Ready for Change

- Clients can provide their own behavior without modifying Counter
- Multiple listeners can be attached dynamically
- Listeners can be added/removed at runtime

## Concurrency Considerations

The Counter creates events that may be handled by multiple listeners:
- The main thread creates the counter and registers listeners
- A background thread continuously increments the counter
- Each increment triggers all registered listener callbacks
- All operations are synchronized to prevent race conditions

## Related Patterns

This callback pattern appears in many contexts:

### GUI Event Handling

```java
JButton button = new JButton("Click me");
button.addActionListener(event -> {
    // Handle button click
});
```

### Web Server Routing

```java
HttpServer server = HttpServer.create(new InetSocketAddress(8081), 0);
server.createContext("/api/", exchange -> {
    // Handle HTTP request
});
```

### Thread Execution

```java
new Thread(() -> {
    // Thread body
}).start();
```

## Benefits of Callbacks

1. **Modularity**: Each module handles its own events rather than one giant input loop
2. **Flexibility**: Behavior can be customized without modifying the implementation
3. **Decoupling**: Event sources don't need to know about specific listener implementations
4. **Extensibility**: New listeners can be added without changing existing code

## License

Based on educational materials from MIT 6.031, licensed under CC BY-SA 4.0.

## References

- [MIT 6.031 Reading 25: Callbacks](https://web.mit.edu/6.031/www/sp21/classes/25-callbacks/)
- [Java Lambda Expressions](https://docs.oracle.com/javase/tutorial/java/javaOO/lambdaexpressions.html)
- [Java Functional Interfaces](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/function/package-summary.html)

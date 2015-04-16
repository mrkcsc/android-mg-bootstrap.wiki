#### Configuration

```java

// Initialize a web socket.
websocket =  MGWebsocket.create();

// Provide it a url - required.
websocket.getConfig().setUrl("ws://10.0.1.11:3001");

// Should messages buffer - optional.
websocket.getConfig().setBuffered(true);

// Time to reconnect, default is ten seconds and
// a null can be provided to disable reconnect.
websocket.getConfig().setReconnectDelay(1000);
```

#### Usage

*Connecting and disconnecting:*

```java
///
/// Connecting and disconnecting:
///

// Open socket.
websocket.connect();

// Close socket.
websocket.disconnect();
```

##### Sending messages to the socket:

```java
///
/// Sending messages to the socket:
///

// You can send a complex object to be serialized.
websocket.message(new ComplexObject());

// Or just a string.
websocket.message("test");
```

```java
///
/// Getting Web Socket state:
///

// Fetch the state.
MGWebsocketState state = websocket.getState();

// Supported states.
public enum MGWebsocketState {

    NOT_YET_CONNECTED, CONNECTING, OPEN, CLOSING, CLOSED
}
```

- Listening for websocket events (also available - getOnOpen, getOnClose and getOnError):

```java
// Listen for messages.
websocket.getOnMessage()
        .subscribe(message -> {
        
            MGLog.e("Message: " + message.getMessageJson());
        });
```

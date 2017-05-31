onConnect | Description
--- | ---
<img src="https://raw.github.com/novoda/merlin/master/releases/res/on_connect.jpg" width="700"/> | **When** the network state changes from disconnected to connected and a successful host ping has completed. <p>**Because** you have just acquired a valid network connection, time to update stale data! />

onDisconnect | Description
--- | ---
<img src="https://raw.github.com/novoda/merlin/master/releases/res/on_disconnect.jpg" width="700"/> | **When** the network state changes from connected to disconnected. <p>**Because** you probably want to tell the user they're now offline! or disable certain functionality until a reliable connection is available again. />

onBind(NetworkStatus networkStatus) | **When** you want to know the current network status, without performing a host ping. **Because** you need to know if a network connection is available quickly.
--- | ---

isConnected() | **When** you want to know the current network status, without performing a host ping. **Because** you need to know if a network connection is available quickly.
--- | ---


## Simple usage

### Get callbacks on connectivity changes

Create Merlin (using `Merlin.Builder()`)

```java
merlin = new Merlin.Builder().withConnectableCallbacks().build(context);
```

Bind and unbind the service in your activity

```java
@Override
protected void onResume() {
    super.onResume();
    merlin.bind();
}

@Override
protected void onPause() {
    merlin.unbind();
    super.onPause();
}
```

Register for callbacks

```java
merlin.registerConnectable(new Connectable() {
        @Override
        public void onConnect() {
            // Do something!
        }
});
```

### Retrieve current network state

Create MerlinsBeard

```java
merlinsBeard = MerlinsBeard.from(context);
```

Use MerlinsBeard to retrieve the current network state

```java
    if (merlinsBeard.isConnected()) {
        // Connected, do something!
    } else {
        // Disconnected, do something!
    }
```

Use MerlinsBeard to retrieve whether there is a wifi connection

```java
    if (merlinsBeard.isConnectedToWifi()) {
        // Connected, do something!
    } else {
        // Disconnected, do something!
    }
```
    
The [`MerlinActivity`](https://github.com/novoda/merlin/blob/master/demo/src/main/java/com/novoda/merlin/demo/presentation/base/MerlinActivity.java) within the demo shows a simple way to declutter Merlin from your main application code.

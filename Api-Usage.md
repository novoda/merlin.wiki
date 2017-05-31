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
onConnect | Description
--- | ---
<img src="https://raw.github.com/novoda/merlin/master/releases/res/on_connect.jpg" width="700"/> | **When** the network state changes from disconnected to connected and a successful host ping has completed. <p>**Because** you have just acquired a valid network connection, time to update stale data!

onDisconnect | Description
--- | ---
<img src="https://raw.github.com/novoda/merlin/master/releases/res/on_disconnect.jpg" width="700"/> | **When** the network state changes from connected to disconnected and a host ping was unsuccessful. <p>**Because** you probably want to tell the user they're now offline! or disable certain functionality until a reliable connection is available again.

onBind(NetworkStatus networkStatus) | **When** you want to know the current network status, without performing a host ping. **Because** you need to know if a network connection is available quickly.
--- | ---

isConnected() | **When** you want to know the current network status, without performing a host ping. **Because** you need to know if a network connection is available quickly.
--- | ---


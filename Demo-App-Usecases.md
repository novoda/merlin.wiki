onConnect() | Description
--- | ---
[[merlin_images/usecase_on_connect.png]] | **When** the network state changes from disconnected to connected and a successful host ping has completed. <p>**Because** you have just acquired a valid network connection, time to update stale data!

<br/>

onDisconnect() | Description
--- | ---
[[merlin_images/usecase_on_disconnect.png]] | **When** the network state changes from connected to disconnected and a host ping was unsuccessful. <p>**Because** you probably want to tell the user they're now offline! or disable certain functionality until a reliable connection is available again.

<br/>

onBind() | Description
--- | ---
Shows as either of the above. | **When** you want to know the current network status, without performing a host ping. <p>**Because** you need to know if a network connection is available quickly.

<br/>

Get Current Status | Description
--- | ---
[[merlin_images/usecase_network_status.png]] | **When** you want to know the current network status, without performing a host ping. <p>**Because** you need to know if a network connection is available quickly.

<br/>

Is connected to Wifi | Description
--- | ---
[[merlin_images/usecase_is_wifi_connected.png]] | **When** you want to know the whether you are connected to Wifi, without performing a host ping. <p>**Because** you need to know if you are connected to Wifi.

<br/>

Is connected to mobile network | Description
--- | ---
[[merlin_images/usecase_is_mobile_connected.png]] | **When** you want to know whether you are connected to a mobile network without performing a host ping. <p>**Because** you need to know if you are connected to a mobile network.

<br/>

Get network subtype | Description
--- | ---
[[merlin_images/usecase_mobile_subtype.png]] | **When** you want to know the mobile network subtype. <p>**Because** you need to know the subtype to which your mobile network belongs.
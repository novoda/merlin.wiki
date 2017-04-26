[Download the jar from here](https://github.com/novoda/merlin/raw/master/releases/merlin-core-v0.4.1.jar)

or if you're using Maven

*The repository is needed until the project is released on Maven Central, sorry about that*

```xml
<repositories>
    <repository>
      <id>public-mvn-repo-releases</id>
      <url>https://github.com/novoda/public-mvn-repo/raw/master/releases</url>
    </repository>
</repositories>

<dependency>
  <groupId>com.novoda.merlin</groupId>
  <artifactId>merlin-core</artifactId>
  <version>0.4.1</version>
</dependency>
```


## Setup

You'll need to add a few things to your manifest :

These permissions (if you don't already have them)

```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
```

this service

```xml
<service android:exported="false" android:name="com.novoda.merlin.service.MerlinService" />
```

and this receiver
```
    <receiver android:name="com.novoda.merlin.receiver.ConnectivityReceiver">
      <intent-filter>
        <action android:name="android.net.conn.CONNECTIVITY_CHANGE" />
      </intent-filter>
    </receiver>
```
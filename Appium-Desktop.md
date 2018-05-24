#### Add Environment Variables

```python
$ vi ~/.bash_profile
```

```python
export JAVA_HOME=/Library/Java/JavaVirtualMachines/jdk1.8.0_172.jdk/Contents/Home
export ANDROID_HOME=/Users/cell/Library/Android/sdk
export PATH=$PATH:$ANDROID_HOME/tools:$ANDROID_HOME/platform-tools
```


#### Appium Capabilities

```python
{
  "appPackage": "com.chbreeze.jikbang4a",
  "appActivity": "MainActivity",
  "platformName": "Android",
  "platformVersion": "7.1.1",
  "deviceName": "emulator-5554",
  "app": "/Users/cell/zigbang_app_monitoring/apps/zigbang_play_release_4.13.30(315).apk",
  "fullReset": "False",
  "noReset": "True"
}
```

##### Error starting Appium server: listen EADDRINUSE 0.0.0.0:4723 에러 발생 시

```python
$ sudo lsof -PiTCP -sTCP:LISTEN
```

```python
  COMMAND     PID USER   FD   TYPE             DEVICE SIZE/OFF NODE NAME
$ node      59006 cell   11u  IPv4 0x7cd7981be40308d1      0t0  TCP *:4723 (LISTEN)
```

```python
$ kill -9 {PID}
```
# Setting up Venue on Android

### Prerequisites  
* Node 6 - tip install nvm with `sudo apt-get install nvm` then run `nvm use 6`  
* react-native-cli - use  `npm install -g react-native-cli`  
* adb - use `sudo apt-get install adb`  
* [Android SDK](https://developer.android.com/studio/index.html)

### Build & development
Make sure that you are using node 6  
`nvm use 6`  

Check your connected devices  
`adb devices`  

Start the server  
`adb start-server`  

Set up the proxy between the port on the phone and computer  
`adb reverse tcp:8081 tcp:8081`  

Set up the android app on your phone  
`react-native run-android`  

Start the app  
`react-native start`

# Setting up Venue on Android

### Prerequisites  
* Node 6 
  * Tip - install [nvm (Node Version Manager)](https://github.com/creationix/nvm/blob/master/README.markdown) then run `nvm use 6`  
* react-native-cli 
  * to install, run `npm install -g react-native-cli`  
* [Android SDK](https://developer.android.com/studio/index.html)

### Build & development
Clone the repository  
`git clone https://github.com/rcos/venue-react-native.git`  

Move into the directory  
`cd venue-react-native`  

Install Dependencies  
`npm install`  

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

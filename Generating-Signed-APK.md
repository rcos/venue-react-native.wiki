Please read through the [React Native Generating Signed APK Documentation](https://facebook.github.io/react-native/docs/signed-apk-android.html) for instruction and documentation on generating a signed APK. Below is a truncated list of commands needed to generating a signed APK.

### Overview of Commands

#### Generating a signing key
`$ keytool -genkey -v -keystore my-release-key.keystore -alias my-key-alias -keyalg RSA -keysize 2048 -validity 10000`

> This command prompts you for passwords for the keystore and key, and to provide the Distinguished Name fields for your key. It then generates the keystore as a file called my-release-key.keystore.

#### Setting up gradle variables

1. Place the my-release-key.keystore file under the android/app directory in your project folder.
2. Edit the file ~/.gradle/gradle.properties and add the following (replace ***** with the correct keystore password, alias and key password)


`MYAPP_RELEASE_STORE_FILE=my-release-key.keystore`  
`MYAPP_RELEASE_KEY_ALIAS=my-key-alias`  
`MYAPP_RELEASE_STORE_PASSWORD=*****`  
`MYAPP_RELEASE_KEY_PASSWORD=*****`  

#### Adding signing config to your app's gradle config  
Edit the file android/app/build.gradle in your project folder and add the signing config,
>...  
android {  
    ...  
    defaultConfig { ... }  
    signingConfigs {  
        release {  
            storeFile file(MYAPP_RELEASE_STORE_FILE)  
            storePassword MYAPP_RELEASE_STORE_PASSWORD  
            keyAlias MYAPP_RELEASE_KEY_ALIAS  
            keyPassword MYAPP_RELEASE_KEY_PASSWORD  
        }  
    }  
    buildTypes {  
        release {  
            ...  
            signingConfig signingConfigs.release  
        }  
    }  
}
...




#### Generating the release APK 

Run the following command in your terminal  
`$ cd android && ./gradlew assembleRelease`  

The generated APK can be found under ` android/app/build/outputs/apk/app-release.apk `
  
### Testing the release build of your app 

`$ cd android && ./gradlew installRelease`  
***
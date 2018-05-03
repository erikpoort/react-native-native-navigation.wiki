Welcome to the react-native-native-navigation wiki!

# Installation
This library is installed the same way as any other library, just run:  
`npm install --save react-native-native-navigation`

Because the library contains native code, you have to link it:  
`react-native link react-native-native-navigation`

## Android
For Android, you need to follow two minor steps before you can get started:
1. Go to your project root /android/app/build.gradle and update the following values:  
minSdkVersion 17  
compileSdkVersion 24  
buildToolsVersion "24.0.3"  
compile "com.android.support:appcompat-v7:24.2.1"  
2. Now find MainActivity.java in your android directory  
Make sure it imports `import com.facebook.react.ReactFragmentActivity;`
And let the class extend `ReactFragmentActivity`

That's it!

# Running
You can now run the project using:  
`react-native run-ios` or `react-native run-android`
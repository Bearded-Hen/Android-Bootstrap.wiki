Welcome to the Android-Bootstrap wiki!

If you have any questions, issues, or just want to let us know where you're using Android Bootstrap, tweet us at [@BeardedHen](https://twitter.com/beardedhen) or email support@beardedhen.com 

Quick Start
===========

 Add the following dependency to your build.gradle:
 
 ```java
 dependencies {
    compile 'com.beardedhen:androidbootstrap:2.0.1'
 }
 ```
 
 You should also override your application class with the following:
 
 ```java
 public class SampleApplication extends Application {
     @Override public void onCreate() {
         super.onCreate();
         TypefaceProvider.registerDefaultIconSets();
     }
 }
 ```
 
 You should then checkout the library and investigate the sample code, which covers most of the features.
 The sample app is also available on [Google Play](https://play.google.com/store/apps/details?id=com.fractalwrench.androidbootstrap.sample).

#Quick Guides

_**Work in progress, these pages refer to an old version of the library and may not be accurate. Checkout the sample code if you are unsure.**_

[Bootstrap Button guide](wiki/Bootstrap-Button)

[Font Awesome Text guide](wiki/Font-Awesome-Text)

[Bootstrap Edit Text guide](wiki/Bootstrap-Edit-Text)

[Bootstrap Thumbnail guide](wiki/Bootstrap-Thumbnail)
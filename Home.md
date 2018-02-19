Admob Adapter
======================

The reference to the [COOK RECIPES](https://github.com/clockbyte/admobadapter/wiki/Cookbook) for people who are in hurry!

The [Admob policies](https://support.google.com/admob/answer/2936217) to be sure that you present your ads in a recommended way.

Admob Adapter is an Android library that makes it easy to integrate [Admob native ads](https://firebase.google.com/docs/admob/android/native) (both Express and Advanced) into ```ListView/RecyclerView``` in the way that is shown in the following image/animation.

<img src="https://raw.githubusercontent.com/clockbyte/admobadapter/master/screenshots/device-2015-08-28-012121.png" width="250"> <img src="https://raw.githubusercontent.com/clockbyte/admobadapter/master/screenshots/device-2018-02-19-205903.png" width="250">  <br/>  <img src="https://raw.githubusercontent.com/clockbyte/admobadapter/master/screenshots/ezgif.com-gif-maker.gif" width="250"> <img src="https://raw.githubusercontent.com/clockbyte/admobadapter/experimental/screenshots/device-2018-02-19-210025.png" width="250">

# Main features

* Publish of the native ads without changing the logic of your ```Adapter```
* Customization: you can easily set the maximum count of ads per list, the count of items shown between ad blocks and a custom layouts for ads blocks.
* Easy to update ad blocks periodically

The admobadapter-sampleapp shows the available features and customizations.

# Installation
Now you are able to link Admobadapter via Gradle like this
```shell
dependencies {
//link other libs
    compile 'com.github.clockbyte:admobadapter:1.x.x'
}
```
[Here](https://github.com/clockbyte/admobadapter/wiki/Installation) you could find more ways.

# Base usage
The quick and dirty start is shown in the sampleapp of the project (to switch the sample between the RecyclerView and ListView examples kindly edit the ```AndroidManifest.xml```)

The Developer's guide on native ads could be found [here](https://developers.google.com/admob/android/native).

The [cook recipes could be found in the Wiki](https://github.com/clockbyte/admobadapter/wiki/Cookbook)

Also feel free to ask me.

# Contributions
Contributions are very welcome. If you find a bug in the library or want an improvement and feel you can work on it yourself, fork + pull request and i'll appreciate it much!

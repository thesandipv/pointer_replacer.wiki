# Welcome to ShowTouchesEnabler Official INFO

## What the app does
This app just enables 'Show Touches' or 'Show Taps' option [found in Settings/Developer Options] in one click.

## Why Extension is Needed and Why it is not On Play Store
In every app there is a property called `targetSdkVersion`, which informs how the app will run on different Android versions.
Due to some limitations 'Show Touches' toggle in My App not work as expected if `targetSdkVersion` set to Latest.
So I have to set `targetSdkVersion` to `22` while releasing app. Everything was fine until Google Play's [new requirement](https://support.google.com/googleplay/android-developer/answer/113469#targetsdk) arrived. As per requirement you can't publish or update app with lower `targetSdkVersion` then `26`

So, I have developed another app with `targetSdkVersion` set to `22`. But as per Google Play's requirement I can't publish the app, so you have to install it manually. 

## Is Extension app is Secure
Yes, The Extension is totally secure.
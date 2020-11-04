= Publish

== Art Pipeline

See [Art Pipeline](https://github.com/Indigemoji-Australia/indigemoji-app/wiki/Art-Pipeline) for content updates

== Code

Update new version and record in build history

* update package.json version (e.g. "1.1.6")
* Update defaultConfig versionCode (e.g. 7) and versionName (e.g. "1.1") in android/app/build.gradle

QA on both simulators

* npm run android
* npm run ios (OX only)

== Android Studio
* Create or locate local my-upload-key.keystore file and password (for next step)
* Build | Generate Signed Bundle or API | Android App Bundle | Next
Confirm

== Google Play Console

https://play.google.com/apps/publish/?account=5462386026761720595#AppDashboardPlace:p=com.indigemoji&appid=4974259043222553690

Release Management | App Releases | <RElease Phase> | Create Release

Upload new binary (.aab file in android/app/release) as Beta 

QA Beta

"Release to Production" when approved

== Xcode

Update version build in ALL Targets 
* indiemoji
* indiemoji-tvos
* indiemoji-stickers
CFBuildVersion value

NOTE - you can't resubmit same version build string e.g. version 1.1 build 6 and there is no way to revert a published build - any issues - create new build and publish. Get your versions right first!

QA in Simulator | iPhone 11

Product | Archive
Login to app store

Check both boxes on bitcode question screen

== Indigemoji | TestFlight

Add new build to test distribution group

== Indigemoji | App Store  

NOTE - Publish new release to TestFlight first. Once approved you can distribute for beta testing but another approval step required before same build can be released for app store 

https://help.apple.com/app-store-connect/#/dev7cbda8c55

+ Version or Platform

https://appstoreconnect.apple.com/WebObjects/iTunesConnect.woa/ra/ng/app/1484422633/ios/versioninfo

NOTE - make sure you add correct Build (same as what was approved on TestFlight)

Add Build 

Save

Submit for review

When accepted, set to Release 

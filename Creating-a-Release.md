Before creating a **New Release** you MUST increment the following properties

## Prepare Release
### Repository
`./package.json`
```
"version": "x.x.x",
```

### Android
`./android/app/build.gradle`
```
versionCode x
versionName "x.x.x"
```

### iOS
Open the app in Xcode > General:
- Version: x
- Build: x

## Build Release
### Android
In the root of the app run in terminal command `yarn release $ARG_1 $ARG_2`
```
$ARG_1 = --android
```
Include `$ARG_2` to build .apk file instead of .aab
```
$ARG_2 = --apk
```
### iOS
Xcode > Build: Any iOS Device (arm64) > Product > Archive

## Deploy changes to CodePush
In the root of the app run in terminal command `yarn deploy $ARG_1 $ARG_2`
```
$ARG_1 = --all / --android / --ios
$ARG_2 = --staging / --production / --promote
```
# Xcode

## CLI

### List Devices

```sh
xcrun xctrace list devices
```

### Check Targets, Build Configurations and Schemes

```sh
xcodebuild -list -project $APP_NAME.xcodeproj
```

### Check Bundle ID

```sh
xcodebuild                             \
    -project       $APP_NAME.xcodeproj \
    -scheme        $SCHEME             \
    -configuration $CONFIGURATION      \
    -showBuildSettings                 \
    2>/dev/null                        \
| grep PRODUCT_BUNDLE_IDENTIFIER
```

### Check Build Output Directory Path

```sh
xcodebuild                             \
    -project       $APP_NAME.xcodeproj \
    -scheme        $SCHEME             \
    -configuration $CONFIGURATION      \
    -destination   "id=$UDID"          \
    -showBuildSettings                 \
    2>/dev/null                        \
| awk '$1=="TARGET_BUILD_DIR"{print $3}'
```

### Build App

```sh
xcodebuild                               \
    -project       $APP_NAME.xcodeproj   \
    -scheme        $SCHEME               \
    -configuration $CONFIGURATION        \
    -destination   "id=$UDID"            \
    -allowProvisioningUpdates            \
    -allowProvisioningDeviceRegistration \
    build
```

### Install App to Device

```sh
xcrun devicectl device install app --device $UDID $APP_FILE_PATAH
```

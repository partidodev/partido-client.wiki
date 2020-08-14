# Create production releases

## Release for Google Play Store

To prepare a release, adjust the marked entries in the file `<partido-project>/android/app/build.gradle`:

```
    compileSdkVersion 29                                # <-- set to latest SDK

    ...

    defaultConfig {
        applicationId "net.fosforito.partido"
        minSdkVersion 24                                # <-- (optional, if needed)
        targetSdkVersion 29                             # <-- set to latest SDK
        versionCode 4                                   # <-- increment every release by 1 
        versionName "2.0.0"                             # <-- increment every release pendinng on changes
        testInstrumentationRunner "android.support.test.runner.AndroidJUnitRunner"
    }
```

To create a release for Google Play Store, you need to specify the upload key's credentials and the keystore location details in a file named `key.properties` inside the `<partido-project>/android/` folder with the following contents:

```
storePassword=xyz                   # password of keystore
keyPassword=xyz                     # password of key
keyAlias=key0                       # alias of key
storeFile=../../../keystore.jks     # location of keystore (relative to <partido-project>/android/app/build.gradle)
```

This file (and the upload key / keystore) should not be uploaded to the git repository! .git-ignore contains an entry for `android/key.properties`.

## Release for Web

Run the following command in the project root folder:

```flutter build web```

The outputs are placed in `<partido-project>/build/web` and can be served directly.

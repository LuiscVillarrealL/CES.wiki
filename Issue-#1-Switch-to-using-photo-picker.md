# Issue description
## Repository
Github

## Link
https://github.com/CatimaLoyalty/Android/issues/1261

## Description
Modify the code to use the new standard "Photo Picker" for Android.
 
The new standard is defined here: https://developer.android.com/training/data-storage/shared/photopicker

Avoid auto-installing things from Google Play Services, because the owner dislikes apps doing system-level things without the permission of the user. 
Just use this new standard if it is available in the Android Version. We'll always use the picker for just one single image.

This will apply to all photo pickers:
- Adding a card from file on the + screen
- Setting an icon
- Setting a photo

## Important Information
- The Photo Picker is a new approach in Android for allowing users to select and import images into their apps.
- Alternative to the older approach of using the system's built-in Gallery app or Intent chooser to select images.
- New feature of the Android Jetpack library.
- Allows developers to embed a user-friendly photo picker directly into their app's UI, which provides a consistent and reliable way for users to select images or videos.
- The photo picker is available on devices that Run Android 11 (API level 30) or higher (without any automatic installation of the backported photo picker)

## Some benefits of using the Photo Picker approach include
- Provides a consistent and reliable way for users to select and import images or videos using the phone.
- Provides more control over image selection and import, such as the ability to filter images by type or size, or to restrict access to specific image sources.

# Requirements
## User stories
[the next user stories are for users with Android phones that have an Android version higher than 11]
- As a user of the app Catima, I want to Add a QRCode or BarCode to my new card using the new photo picker so that I can use my photos in a reliable way.
- As a user of the app Catima, I want to Add an Icon to my new card using the new photo picker so that I can use my photos in a reliable way.
- As a user of the app Catima, I want to Edit an Icon to my existing card using the new photo picker so that I can use my photos in a reliable way.
- As a user of the app Catima, I want to Add a Front or Back Image associated to my new card using the new photo picker so that I can use my photos in a reliable way.
- As a user of the app Catima, I want to Edit a Front or Back Image associated to my new card using the new photo picker so that I can use my photos in a reliable way.

## Use case diagram
<img width="507" alt="image" src="https://user-images.githubusercontent.com/48328690/236449059-c66aa3a5-db4e-41ad-9da3-2463bacf0a14.png">

In this diagram we are representing the different use cases that are related to the issue. we color on blue the items that we need to modify for make sure that User stories are working properly.

## Source code files
### File: app\build.gradle
Here we could add some libraries and define some properties for the project:
~~~
dependencies {
// AndroidX
    implementation 'androidx.appcompat:appcompat:1.6.1'
    implementation 'androidx.constraintlayout:constraintlayout:2.1.4'
    implementation 'androidx.exifinterface:exifinterface:1.3.6'
    implementation 'androidx.palette:palette:1.0.0'
    implementation 'androidx.preference:preference:1.2.0'
    implementation 'com.google.android.material:material:1.8.0'
    implementation 'com.github.yalantis:ucrop:2.2.8'
    coreLibraryDesugaring 'com.android.tools:desugar_jdk_libs:2.0.3'
    //...
}
~~~

### File: app\src\main\java\protect\card_locker\ScanActivity.java
The scan activity helps the user to scan a QRCode or BarCode and add it to a card. This file has a function that help adding the barCode or the QRCode from an image:
~~~java
private void addFromImageAfterPermission() {
        Intent photoPickerIntent = new Intent(Intent.ACTION_PICK);
        photoPickerIntent.setType("image/*");
        Intent contentIntent = new Intent(Intent.ACTION_GET_CONTENT);
        contentIntent.setType("image/*");

        Intent chooserIntent = Intent.createChooser(photoPickerIntent, getString(R.string.addFromImage));
        chooserIntent.putExtra(Intent.EXTRA_INITIAL_INTENTS, new Intent[] { contentIntent });
        try {
            photoPickerLauncher.launch(chooserIntent);
        } catch (ActivityNotFoundException e) {
            Toast.makeText(getApplicationContext(), R.string.failedLaunchingPhotoPicker, Toast.LENGTH_LONG).show();
            Log.e(TAG, "No activity found to handle intent", e);
        }
    }
~~~
### Flie: app\src\main\java\protect\card_locker\LoyaltyCardEditActivity.java
The Loyalty Card Edit activity helps the user to define images for a specific part of a card. This file has a function that help adding an image for an icon of a card or a front or back photo of the card:
~~~java
private void selectImageFromGallery(int type) {
        mRequestedImage = type;

        Intent photoPickerIntent = new Intent(Intent.ACTION_PICK);
        photoPickerIntent.setType("image/*");
        Intent contentIntent = new Intent(Intent.ACTION_GET_CONTENT);
        contentIntent.setType("image/*");
        Intent chooserIntent = Intent.createChooser(photoPickerIntent, getString(R.string.addFromImage));
        chooserIntent.putExtra(Intent.EXTRA_INITIAL_INTENTS, new Intent[] { contentIntent });

        try {
            mPhotoPickerLauncher.launch(chooserIntent);
        } catch (ActivityNotFoundException e) {
            Toast.makeText(getApplicationContext(), R.string.failedLaunchingPhotoPicker, Toast.LENGTH_LONG).show();
            Log.e(TAG, "No activity found to handle intent", e);
        }
    }
~~~

# Design of the fix
# Fix source code

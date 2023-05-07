# Issue description
## Repository
Github

## Link
https://github.com/CatimaLoyalty/Android/issues/1261

pull request: https://github.com/CatimaLoyalty/Android/pull/1288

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

# Fix source code

The first thing to find is where the code has to be updated in this case is the way in which images are selected. First, we have to look for situations in which the user is allowed to select an image from his gallery or his files. We found that the user is allowed to select an image in three cases:

- When you create a card, you can define an icon or image / in the Photos tab (define the front and back images).
- When editing a card, you can define an icon or image / in the Photos tab (define the front and back images).
- When you want to extract a barcode or QR code. 

I started looking through the layout for the ids of the buttons that led to these operations.

![image](https://user-images.githubusercontent.com/48328690/236690404-286a1570-d84d-4d05-a1d3-52e8c23cb6d4.png)

![image](https://user-images.githubusercontent.com/48328690/236690387-1af4e478-fd28-4a6a-9769-3c26ecbff526.png)


For example, in case 3: there is a button with the ID: addFromImage that is used in the activity: ScanActivity. After finding the buttons, we have to look for the functions that are called by them and where we want to make a change in the way it currently operates.

![image](https://user-images.githubusercontent.com/48328690/236690431-18bbad9c-aec4-4215-9f26-c2dae2e390d4.png)
![image](https://user-images.githubusercontent.com/48328690/236690472-a28f623c-6f8c-4c75-aeba-3c3066005ae0.png)


To analyze a simple example of what I am looking for, I used ChatGPT to generate a code that, when crushing a button, allows me to select an image from my files, and what was generated was the following code:
~~~java
Button selectImageBtn = findViewById(R.id.selectImageBtn);
selectImageBtn.setOnClickListener(new View. OnClickListener() {
    @Override
    public void onClick(View v) {
        //Create an intent to open the file chooser
        Intent intent = new Intent(Intent.ACTION_GET_CONTENT);
        intent.setType("image/*");

        //Start the activity to select a file
        startActivityForResult(Intent.createChooser(intent, " Select Picture"), PICK_IMAGE_REQUEST);
    }
});

//Override the onActivityResult method to handle the result of the file chooser activity
@Override
protected void onActivityResult(int requestCode, int resultCode, Intent data) { 
super.onActivityResult(requestCode, resultCode, data);

if (requestCode == PICK_IMAGE_REQUEST && resultCode == RESULT_OK  && data != null && data.getData() != null) {
        //Get the selected image URI
        Uri selectedImageUri = data.getData();

        //Do something with the selected image URI, such as display it in an ImageView
        ImageView imageView = findViewById(R.id.imageView);
        imageView.setImageURI(selectedImageUri);
    }
}
~~~

Within the code I found that it leads to require permissions and if these are accepted then executed a certain function (in this case addFromImageAfterPermission):
 
![image](https://user-images.githubusercontent.com/48328690/236691523-0642bd94-c0d5-4583-bfa9-c70d14f66e7e.png)

In that function was the following code which in principle is our goal to modify:
 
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

Analysis of the code:
1.	The method starts by creating two intents: "photoPickerIntent" and "contentIntent". Both intents have the type "image/*", which means that they will only show images to the user.
2.	The "photoPickerIntent" is created using the "ACTION_PICK" action, which will open the device's gallery app.
3.	The "contentIntent" is created using the "ACTION_GET_CONTENT" action, which will open a file picker.
4.	The "chooserIntent" was created using the "createChooser" method, which allows the user to choose between the gallery and file picker options. 

The changes that we made in the code to fulfill the goal of refactoring the way to select an image of the phone in the application.
 
~~~java
private void addFromImageAfterPermission() {
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.R) {
            // Use the new photo picker on devices where it is available
            try {
                // Registers a photo picker activity launcher in single-select mode.
                pickMedia.launch(new PickVisualMediaRequest.Builder()
                        .setMediaType(ActivityResultContracts.PickVisualMedia.ImageOnly.INSTANCE)
                        .build());
            } catch (ActivityNotFoundException e) {
                Toast.makeText(getApplicationContext(), R.string.failedLaunchingPhotoPicker, Toast.LENGTH_LONG).show();
                Log.e(TAG, "No activity found to handle intent", e);
            }
        } else {
            Intent photoPickerIntent = new Intent(Intent.ACTION_PICK);
            photoPickerIntent.setType("image/*");
            Intent contentIntent = new Intent(Intent.ACTION_GET_CONTENT);
            contentIntent.setType("image/*");

            Intent chooserIntent = Intent.createChooser(photoPickerIntent, getString(R.string.addFromImage));
            chooserIntent.putExtra(Intent.EXTRA_INITIAL_INTENTS, new Intent[]{contentIntent});
            try {
                photoPickerLauncher.launch(chooserIntent);
            } catch (ActivityNotFoundException e) {
                Toast.makeText(getApplicationContext(), R.string.failedLaunchingPhotoPicker, Toast.LENGTH_LONG).show();
                Log.e(TAG, "No activity found to handle intent", e);
            }
        }
    }
~~~

For the edit layer we found that thumbnail variable is the layout part that when is clicked the Choose card image is performed.

![image](https://user-images.githubusercontent.com/48328690/236692030-bbc42612-4b80-4a6a-9c9c-fbf3a032535e.png)
![image](https://user-images.githubusercontent.com/48328690/236692039-903b6b56-fe2f-4cf8-b8f0-7beb9f23f651.png)
![image](https://user-images.githubusercontent.com/48328690/236692063-4a5013a5-5c27-4455-a88b-fc718796ac55.png)
 
This class contains the logic to execute when a certain item is clicked within the view so we found that there were defined the different options for the elements that interested us that in this case were: cardImageFront, cardImageBack and thumbnail.
But what really interested us is when the option _select image from gallery_ was selected:
 
![image](https://user-images.githubusercontent.com/48328690/236692144-407988e8-e7d7-4c0a-8d3c-fdd896828441.png)

We realized that this piece of code only dealt with the permissions so searching through the word image we found the following function which was executed if the permissions were given correctly:
 
![image](https://user-images.githubusercontent.com/48328690/236692256-36992757-b8d9-467a-a261-2baa30cb6feb.png)

We used the same logic as the first example, to use the new photo picker.

~~~java
private void selectImageFromGallery(int type) {
        mRequestedImage = type;

        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.R) {
            // Use the new photo picker on devices where it is available
            try {
                // Registers a photo picker activity launcher in single-select mode.
                pickMedia.launch(new PickVisualMediaRequest.Builder()
                        .setMediaType(ActivityResultContracts.PickVisualMedia.ImageOnly.INSTANCE)
                        .build());
            } catch (ActivityNotFoundException e) {
                Toast.makeText(getApplicationContext(), R.string.failedLaunchingPhotoPicker, Toast.LENGTH_LONG).show();
                Log.e(TAG, "No activity found to handle intent", e);
            }
        } else {
            Intent photoPickerIntent = new Intent(Intent.ACTION_PICK);
            photoPickerIntent.setType("image/*");
            Intent contentIntent = new Intent(Intent.ACTION_GET_CONTENT);
            contentIntent.setType("image/*");
            Intent chooserIntent = Intent.createChooser(photoPickerIntent, getString(R.string.addFromImage));
            chooserIntent.putExtra(Intent.EXTRA_INITIAL_INTENTS, new Intent[]{contentIntent});

            try {
                mPhotoPickerLauncher.launch(chooserIntent);
            } catch (ActivityNotFoundException e) {
                Toast.makeText(getApplicationContext(), R.string.failedLaunchingPhotoPicker, Toast.LENGTH_LONG).show();
                Log.e(TAG, "No activity found to handle intent", e);
            }
        }
    }
~~~
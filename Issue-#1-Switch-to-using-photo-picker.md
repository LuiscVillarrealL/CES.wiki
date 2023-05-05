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

The first thing to see where the code has to be updated in this case is the way in which images are selected. First, you have to look for situations in which the user is allowed to select an image from his gallery or his files. We found that the user is allowed to select an image in three cases:

- When you create a card, you can define an icon or image / in the Photos tab (define the front and back images).
- When editing a card, you can define an icon or image / in the Photos tab (define the front and back images).
- When you want to extract a barcode or QR code. I started looking through the layout for the ids of the buttons that led to these operations.

For example, in case 3: there is a button with the ID: addFromImage that is used in the activity: ScanActivity. After finding the buttons, we have to look for the functions that are called by them and where we want to make a change in the way it currently operates.

To analyze a simple example of what I am looking for, I used Chatgpt to generate a code that, when crushing a button, allows me to select an image from my files, and what was generated was the following:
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
 
In that function wasthe following code which in principle is our goal to modify:
 
Analysis of the code:
1.	The method starts by creating two intents: "photoPickerIntent" and "contentIntent". Both intents have the type "image/*", which means that they will only show images to the user.
2.	The "photoPickerIntent" is created using the "ACTION_PICK" action, which will open the device's gallery app and allow the user to select an image.
3.	The "contentIntent" is created using the "ACTION_GET_CONTENT" action, which will open a file picker and allow the user to select an image from any file manager app on the device.
4.	The "chooserIntent" is created using the "createChooser" method, which allows the user to choose between the gallery and file picker options. The title of the chooser dialog is set to the string resource "R.string.addFromImage".
5.	An extra intent is added to the chooser intent using the "putExtra" method. This extra intent is the "contentIntent" created earlier, which will show up as a second option in the chooser dialog.
6.	Finally, the "photoPickerLauncher" is launched using the "launch" method, which takes the chooser intent as a parameter. This method will open the chooser dialog and allow the user to select an image. If no app is available to handle the intent, the "ActivityNotFoundException" will be caught and a toast message will be displayed to the user.
The changes that we made in the code to fulfill the goal of refactor the way to use an image of the phone in the application.
 

For the edit layer we found that thumbnail variable is the layout part that when is clicked the Choose card image is performed.
 
 
 
This class contains the logic to execute when a certain item is clicked within the view so we found that there were defined the different options for the elements that interested us that in this case were: cardImageFront, cardImageBack and thumbnail.
But what really interested us is when theoption select image from gallery was selected:
 
We realized that this piece of code only dealt with the permissions so searching through the word image we found the following function which was executed if the permissions were given correctly:
 

•	issue. Identify the issue using the issue system of the project (GitHub, Bitbucket, Track, etc.), study it, and describe it very shortly, compiling the most relevant information you found about it.
•	requirements. If applicable, describe the application's requirements (web, mobile, desktop) underlying the issue in its context. You can tell it in the form of feature descriptions, user stories, use cases, and if applicable, add screenshots.
•	Source code files. List the names of the files and code fragments, directly and indirectly, involved with the issue.
•	design of the fix. Do a short UML diagram that helps illustrate how you plan to fix the problem. You may use one or all UML diagrams (classes, sequence, states, etc.)
•	fix source code. Describe the code you wrote to resolve the issue, packaging it as a patch file.
•	submit the fix. Submit the fix to the project as a pull request or a patch, depending on how it is supposed to submit fixes in your project.



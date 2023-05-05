# Issue #1: Switch to using photo picker

## Issue description:
### Repository: 
Github
### Link: 
https://github.com/CatimaLoyalty/Android/issues/1261
### Description: 
Modify the code to use the new standard "Photo Picker" for Android.
 
The new standard is defined here: https://developer.android.com/training/data-storage/shared/photopicker

Avoid auto-installing things from Google Play Services, because the owner dislikes apps doing system-level things without the permission of the user. 
Just use this new standard if it is available in the Android Version. We'll always use the picker for just one single image.

This will apply to all photo pickers:
- Adding a card from file on the + screen
- Setting an icon
- Setting a photo
### Important Information:
- The Photo Picker is a new approach in Android for allowing users to select and import images into their apps.
- Alternative to the older approach of using the system's built-in Gallery app or Intent chooser to select images.
- New feature of the Android Jetpack library.
- Allows developers to embed a user-friendly photo picker directly into their app's UI, which provides a consistent and reliable way for users to select images or videos.
- The photo picker is available on devices that Run Android 11 (API level 30) or higher (without any automatic installation of the backported photo picker)

### Some benefits of using the Photo Picker approach include:
- Provides a consistent and reliable way for users to select and import images or videos using the phone.
- Provides more control over image selection and import, such as the ability to filter images by type or size, or to restrict access to specific image sources.


# Issue #2: 
- link: https://github.com/CatimaLoyalty/Android/issues/1211

This bug happens when using the app and trying to take a picture after the user disabled the camera of the phone. A try catch was already implemented but the crash was still  happening. While investigating why the try catch wasnt catching the original exception, i found out that this problem had happened to other people in others apps, the problem was that there was a different 'hidden' exception happening but the try catches would catch a different one that wasnt  causing the crash. When catching the 'hidden' one, the crash went away.

## File used: LoyaltyCardEditActivity.java
### Before 
                     
                       try {
                            callable.call();
                        } catch (Exception e) {
                            e.printStackTrace();

                            // Rethrow as NoSuchElementException
                            // This isn't really true, but a View.OnClickListener doesn't allow throwing other types
                            throw new NoSuchElementException(e.getMessage());
                        }
                    })

### After

                        try {
                            callable.call();
                        }catch(ActivityNotFoundException e){

                            Toast.makeText(getApplicationContext(), "Camera disabled",
                                    Toast.LENGTH_SHORT).show();

                            e.printStackTrace();
                        } catch (Exception e) {
                            e.printStackTrace();

                            // Rethrow as NoSuchElementException
                            // This isn't really true, but a View.OnClickListener doesn't allow throwing other types
                            throw new NoSuchElementException(e.getMessage());
                        }
                    })

### Conclusion for issue
At the end, this seemly complicated issue ended up being badly placed exception catched. It was solved by just adding the
correct catch but the exception wasnt easy to find.

# Issue #1: 
- link: https://github.com/CatimaLoyalty/Android/issues/1261

Why this issue is important?
The Photo Picker is a new approach in Android for allowing users to select and import images into their apps. It is an alternative to the older approach of using the system's built-in Gallery app or Intent chooser to select images, which has some limitations and inconsistencies across different Android devices and versions.

The Photo Picker is a new feature of the Android Jetpack library, specifically the "CameraX" library, which provides a higher-level, simplified API for working with the camera and image-related functionality on Android devices. The Photo Picker API allows developers to embed a user-friendly photo picker directly into their app's UI, which provides a consistent and reliable way for users to select images from various sources, such as the device's gallery, cloud storage services, or social media platforms.

Some benefits of using the Photo Picker approach include:

It provides a consistent and reliable way for users to select and import images across different Android devices and versions.
It allows developers to customize the user interface and user experience of the photo picker to match their app's design and branding.
It provides more granular control over image selection and import, such as the ability to filter images by type or size, or to restrict access to specific image sources.
It integrates seamlessly with the CameraX library, which provides a simplified and standardized API for working with images and the camera on Android devices.
Overall, the Photo Picker is a modern and user-friendly approach to image selection and import on Android, and is a welcome addition to the Android developer toolkit.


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
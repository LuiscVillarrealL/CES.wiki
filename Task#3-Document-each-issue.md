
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

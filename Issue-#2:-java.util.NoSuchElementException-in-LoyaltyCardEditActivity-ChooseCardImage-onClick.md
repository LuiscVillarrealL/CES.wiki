
# Issue Description and Requirements  
- link: https://github.com/CatimaLoyalty/Android/issues/1211

This bug happens when using the app and trying to take a picture after the user disabled the camera of the phone by force. A try catch was already implemented but it wasnt catching the exception. 

![](https://i.postimg.cc/75xZ4g2h/error.jpg)

The first idea to solve the issue was trying to do a validation before calling the camera, but since the camera was supposed to be online, the application would think it was still working.
While investigating why the try catch wasnt catching the original exception, i found out that the exception showing at the logs was actually  thrown by the user and a different 'hidden' exception was the one causing the crash. I commented all the validations already implemented and found out the real exception causing the crash.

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

![](https://i.postimg.cc/XrQ7Ypf8/solved.jpg)

### Conclusion for issue
At the end, this seemly complicated issue ended up being badly placed exception catch. It was solved by just adding the
correct catch but the exception wasnt easy to find. The reason it was so apparently difficult, and it wasnt found until now, its because 
newer android OSs have failsafe features against this and it wont let the user disable the camera when its being used.

Right now the PR has been sent and its beeing reviewed by the owner of the app.

In the Spring 2019 semester, our team had to restart this project from scratch. There was a previous team who worked on this project, but the work was lost. As a result, we made several decisions and implemented numerous solutions that allows the application to function smoothly and made it more robust. On this page, we will document those details so that later teams will be aware of the decisions we made so that they can avoid repeating our mistakes or altering the project in a way that breaks the application.

## NenuQRCode
_NenuQRCode_ is a heavily modified class that combines code from an [article](https://medium.com/@adrian.n/reading-and-generating-qr-codes-with-c-in-unity-3d-the-easy-way-a25e1d85ba51) written by Adrian Nenu and Unity's [PhotoCapture](https://docs.unity3d.com/560/Documentation/ScriptReference/VR.WSA.WebCam.PhotoCapture.html) class for scanning QR codes.

The code from Adrian Nenu's article gave us a base for our own QR code scanner. It allowed us to scan a single QR code and retrieve the text stored inside. One problem it posed was that the function used to show the camera's perspective to the user does not work properly on the HoloLens. This prompted us to use the approach taken in the `PhotoCapture` code. By saving each picture the camera takes as a texture, we can apply the texture to a `quad` that is in the user's view. When the camera sees a QR code, we save the text but the camera continues to run, so we added a line to stop the camera. However, abruptly stopping the camera causes the an error to come up; this led into the implementation of states. Lastly, we pass the saved text (which is in the form of a URL) to the _WWWHandler_.

**SIDE NOTE:** Implementing PhotoCapture on its own DOES NOT work. It makes the camera view significantly more choppy and delays the functionality of QR code scanning.

## WWWHandler
_WWWHandler_ is the class that handles 


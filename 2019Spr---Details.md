In the Spring 2019 semester, our team had to restart this project from scratch. There was a previous team who worked on this project, but the work was lost. As a result, we made several decisions and implemented numerous solutions that allows the application to function smoothly and made it more robust. On this page, we will document those details so that later teams will be aware of the decisions we made so that they can avoid repeating our mistakes or altering the project in a way that breaks the application.

## NenuQRCode
_NenuQRCode_ is a heavily modified class that combines code from an [article](https://medium.com/@adrian.n/reading-and-generating-qr-codes-with-c-in-unity-3d-the-easy-way-a25e1d85ba51) written by Adrian Nenu and Unity's [PhotoCapture](https://docs.unity3d.com/560/Documentation/ScriptReference/VR.WSA.WebCam.PhotoCapture.html) class for scanning QR codes.

The code from Adrian Nenu's article gave us a base for our own QR code scanner. It allowed us to scan a single QR code and retrieve the text stored inside. One problem it posed was that the function used to show the camera's perspective to the user does not work properly on the HoloLens. This prompted us to use the approach taken in the `PhotoCapture` code. By saving each picture the camera takes as a texture, we can apply the texture to a `quad` that is in the user's view. When the camera sees a QR code, we save the text but the camera continues to run, so we added a line to stop the camera. However, abruptly stopping the camera causes the an error to come up; this led into the implementation of states. Lastly, we pass the saved text (which is in the form of a URL) to the _WWWHandler_.

**SIDE NOTE:** Implementing PhotoCapture on its own DOES NOT work. It makes the camera view significantly more choppy and delays the functionality of QR code scanning.

## WWWHandler
_WWWHandler_ combines the Unity documentation for [downloading an asset bundle](https://docs.unity3d.com/Manual/UnityWebRequest-DownloadingAssetBundle.html) and [loading asset bundles](https://docs.unity3d.com/Manual/AssetBundles-Native.html) into a single class.

By combining these two classes, the functionality of the downloading and loading objects into the application seemed very straight-forward and easy. However, the difficulty comes in when we try to use it dynamically or for bigger asset bundles. The constraint placed on us by the `LoadAsset` function is that we need to know the name of the file we want to load from the asset bundle. The goal of the project was to create a dynamic application that would allows us to load objects without needing to edit the application; in other words, we will not and cannot know the names of all the objects in any of the asset bundles we are loading. The solution to this was to create a "standard form" for the asset bundles.

#### JSON Files
In each asset bundle, we package two JSON files along with the prefab files: `info.json` and `objects.json`. `info.json` contains only the name of the asset bundle in the form of a string in a JSON object. On the other hand, `objects.json` contains the names of all the prefab files packaged in the asset bundle in the form of a JSON object that contains multiple strings (see the folders in [Assets/Prefabs](https://github.com/ambientlab-immersivelearning/ImmersiveLearning/tree/objects/ImmersiveLearning/Assets/Prefabs) of the _objects_ branch). The WWWHandler will deal with all the parsing in order to properly retrieve the names of the objects. Failure to include either of these files may cause the application to crash, but more importantly will make rendering object impossible. 

The rest of WWWHandler is to create additional robustness and preparation for improvements that were planned later in the project. Each object in an asset bundle is saved to a class with the object and its name. Then, all of these objects are added to a list that contains all the objects of an asset bundle. Lastly, an overhead class is created that contains this list of objects and the name of the asset bundle.

## Creating Asset Bundles

* Install Package Manager in Unity.

Asset Bundles are created and stored in the _objects_ branch of this project. We created this project on the assumption instructors would upload asset bundles to a server (ie. UHM EE professor websites) or a student accessible website (ie. Laulima). By isolating the asset bundles in a branch separate from the source code, we could easily create URLs to the asset bundle and store them in a way that the source code would not have direct access to them.

To create an asset bundle:
* Create prefabs in Unity.
* Set them as a part of a asset bundle with a name of your choosing (bottom-right in the Unity screen) _When entering the name of the asset bundle, make sure that it ends with the filetype of `.unity3d` by typing it out._
* Open notepad.
* `info.json`: {"\<bundle name\>.unity3d"} . _Save As_ "info.json" to the folder with the prefabs
* `objects.json`: {"\<object name\>.prefab","\<object name\>.prefab",...} . _Save As_ "objects.json" to folder with prefabs.
* Create asset bundles as a `WSA AssetBundle` using Package Manager,
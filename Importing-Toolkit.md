# Importing the Toolkit Locally

There are two ways to import this toolkit : add the [Unity Package for the Asset Store](TBD) or cloning this repository.

 ## Unity Package (Recommended)
Visit the [Asset Store page](TBD), add it to your assets and import it in Unity. You will also need to import the dependancies in your project and set it up accordingly. They are the desired VR SDK (OpenXR, Meta XR...).
There are 2 dependancies included as dlls in Unity package : CsvHelper and MathNet.Numerics. 

Once done, you can launch one the Toolkit demo located in `/Assets/Visuo-Haptic Toolkit/Sample Scenes/`. See this page for an explanation of what these scenes do and how to use them.

## Cloning this repository
After cloning, you can launch the Unity project (/Visuo-haptic Toolkit/ from the root of the repository). Unity will install the VR SDK dependancies automatically. The project should work out-of-the-box and is configured for the Meta XR SDK.
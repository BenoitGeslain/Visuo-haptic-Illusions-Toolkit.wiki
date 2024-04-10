There are two ways to import this Toolkit: adding the [Unity Package for the Asset Store](TBD) (UNDER CONSTRUCTION) or cloning this repository.

# Unity Package (Recommended)
Visit the [Asset Store page](TBA), add the Toolkit to your assets and import it in Unity. You will also need to import the dependencies in your project and set it up accordingly. They are the desired VR SDK (OpenXR, Meta XR...).
Two dependencies are included as DLLs in this Unity package : CsvHelper and MathNet.Numerics. 

Once done, you can launch one of the Toolkit demos located under `/Assets/Visuo-Haptic Toolkit/Sample Scenes/`. See [this page](TBA) for an explanation of what these scenes do and how to use them.

# Cloning this repository
Clone this repository using your favourite git tool. For example, from the command line:
```
git clone https://github.com/BenoitGeslain/Visuo-haptic-Illusions-Toolkit.git
```
After cloning, you can launch the Unity project (found at the root of the repository under `/Visuo-haptic Toolkit/`). Unity will install the VR SDK dependencies automatically. The project should work out-of-the-box and is configured for the Meta XR SDK.
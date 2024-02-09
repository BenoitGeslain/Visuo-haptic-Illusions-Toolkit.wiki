# Architecture

| TODO: Add Simulation module to image + text
| Translate figure

This toolkit contains 5 main modules:
* [User Input](): This module helps to forward user input to the toolkit. It contains scripts and tools for various VR SDKs (Unity OpenXR and SteamVR)
* [Calibration](Calibration): For positioning the virtual environment so that it coincides with its physical counterpart.
* [Redirection](Redirection): Contains the implementations of visuo-haptic techniques and sufficient structure to apply the redirection to a user.
* [Visualization](Visualization): For checking that techniques work as intended and demonstrating them to participants that are not immersed in VR.
* [Logging](Logging): This module uses the [CsvHelper](https://joshclose.github.io/CsvHelper/) .NET library to log the content of the scene class. By default, it logs the user's hands and head position and orientation, the techniques parameters among other attributes.
* [Simulation](Simulation): For simulating users' hand and body movement.

The figure below illustrates the toolkit architecture and the different interactions between modules.

<img src="https://github.com/BenoitGeslain/Visuo-haptic-Illusions-Toolkit/blob/main/wiki/architecture.png" alt="A figure showing the modules User Input, Calibration, Redirection, Visualization and Logging" width="800"/>
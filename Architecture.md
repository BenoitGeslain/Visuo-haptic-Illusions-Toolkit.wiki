# Architecture

| TODO: Add Simulation module to image + text
| Translate figure

This toolkit contains 5 main modules:
* [User Input](): This module helps to forward user input to the toolkit. It contains scripts and tools for various VR SDKs (Unity OpenXR and SteamVR)
* [Calibration](Calibration): This module provides tools to move and rotate the virtual environment so that it coincides with its physical counterpart.
* [Redirection](Redirection): It countains the implementations of visuo-haptic techniques and sufficient structure to apply the redirection to a user.
* [Visualization](Visualization): It allows to debug that techniques work as intended and to demonstrate them to participants that are not immersed in VR.
* [Logging](Logging): This module uses the [CsvHelper](https://joshclose.github.io/CsvHelper/) .NET library to log the content of the scene class. By default, it logs the user's hands and head position and oreientation, the techniques parameters among other attributes.
* [Siimulation](Siimulation): 

The figure below illustrates the architecture of the toolkit and the different interaction between module.

<img src="https://github.com/BenoitGeslain/Visuo-haptic-Illusions-Toolkit/blob/main/wiki/architecture.png" alt="A figure showing the modules User Input, Calibration, Redirection, Visualization and Logging" width="800"/>
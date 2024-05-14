# Redirection Module

This module includes the implementation of every technique of this toolkit. It also provides an abstraction that allows to easily call a technique through inheritance.

There are 2 main parts in this module:
- [Body Redirection](Body%E2%80%90Hand-Redirection)
- [World Redirection](World-Redirection)

The body redirection part contains all techniques involving the redirection of the user's hand or limb. Although stored in a different folder, the Pseudo-haptic and 3D Interpolation parts depend on Body Redirection because of the high similarities between these concepts.

## Eponym Classes
The main classes that calls the techniques implementation are [BodyRedirection](https://benoitgeslain.github.io/Visuo-haptic-Illusions-Toolkit/classVHToolkit_1_1Redirection_1_1BodyRedirection_1_1BodyRedirection.html) and [WorldRedirection](https://benoitgeslain.github.io/Visuo-haptic-Illusions-Toolkit/classVHToolkit_1_1Redirection_1_1WorldRedirection_1_1WorldRedirection.html). Both inherit from [Interaction](https://benoitgeslain.github.io/Visuo-haptic-Illusions-Toolkit/classVHToolkit_1_1Redirection_1_1Interaction.html), a MonoBehaviour class.

These scripts call the Redirect() function of classes that inherit from [RedirectionTechnique](https://benoitgeslain.github.io/Visuo-haptic-Illusions-Toolkit/classVHToolkit_1_1Redirection_1_1RedirectionTechnique.html). For every technique implemented, we created a class inheriting from RedirectionTechnique (e.g. [Han et al. 2018 Interpolated Reach](https://benoitgeslain.github.io/Visuo-haptic-Illusions-Toolkit/classVHToolkit_1_1Redirection_1_1BodyRedirection_1_1Han2018InterpolatedReach.html)). The aim of the Redirect() function is to compute and apply the redirection to the user's limb or virtual head, see [Body Redirection](https://github.com/BenoitGeslain/Visuo-haptic-Illusions-Toolkit/wiki/Body%E2%80%90Hand-Redirection) and [World Redirection](https://github.com/BenoitGeslain/Visuo-haptic-Illusions-Toolkit/wiki/World-Redirection) for more details. Unique to World Redirection, the WorldRedirection calls the SteerTo() from classes that inherit from [WorldRedirectionStrategy](https://benoitgeslain.github.io/Visuo-haptic-Illusions-Toolkit/classVHToolkit_1_1Redirection_1_1WorldRedirection_1_1WorldRedirectionStrategy.html). This function computes the direction in which the user needs to be redirected. For example, [SteerToCenter](https://benoitgeslain.github.io/Visuo-haptic-Illusions-Toolkit/classVHToolkit_1_1Redirection_1_1WorldRedirection_1_1SteerToCenter.html) returns the direction in which the virtual user is redirected, hence the vector going from the center to the user (pushing the virtual head away from the center, pushed the real user in the center).



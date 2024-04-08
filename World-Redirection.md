# World Redirection

World redirection manipulates the virtual environment around the user, usually so as to control her position and orientation in physical space. A world redirection effect typically comprises two parts:
* a list of redirection targets together with a target selection strategy,
* a redirection technique.

## Target selection strategies

The following strategies are available to World Redirection users.

* [no steering](https://benoitgeslain.github.io/Visuo-haptic-Illusions-Toolkit/classVHToolkit_1_1Redirection_1_1WorldRedirection_1_1NoSteering.html). The user is not redirected.
* [steering towards a center](https://benoitgeslain.github.io/Visuo-haptic-Illusions-Toolkit/classVHToolkit_1_1Redirection_1_1WorldRedirection_1_1SteerToCenter.html). The user is redirected towards a fixed location (the first given target).
* [steering towards an orbit](https://benoitgeslain.github.io/Visuo-haptic-Illusions-Toolkit/classVHToolkit_1_1Redirection_1_1WorldRedirection_1_1SteerToOrbit.html). The user is redirected towards a circular orbit centered at the first given target [REF].
* [steering towards multiple targets](https://benoitgeslain.github.io/Visuo-haptic-Illusions-Toolkit/classVHToolkit_1_1Redirection_1_1WorldRedirection_1_1SteerToMultipleTargets.html). At all times, the active target is the closest to the user.
* [steering in a given direction](https://benoitgeslain.github.io/Visuo-haptic-Illusions-Toolkit/classVHToolkit_1_1Redirection_1_1WorldRedirection_1_1SteerInDirection.html). The user will always be redirected in the specified direction in the local space of the physicalHead Transform.

## Redirection techniques

Once a direction is chosen, a redirection technique can be applied. Implemented techniques include:

* the three redirection components in Razzaque et al., which are:
    - [a constant rotational redirection over time](https://benoitgeslain.github.io/Visuo-haptic-Illusions-Toolkit/classVHToolkit_1_1Redirection_1_1WorldRedirection_1_1Razzaque2001OverTimeRotation.html),
    - [rotational redirection proportional to the user's rotational amplitude](https://benoitgeslain.github.io/Visuo-haptic-Illusions-Toolkit/classVHToolkit_1_1Redirection_1_1WorldRedirection_1_1Razzaque2001Rotational.html). Rotations towards the target direction (resp. away from it) are amplified (resp. attenuated) by constant multiplicative factors.
    - [rotational redirection proportional to the curvature radius of the user's spatial trajectory](https://benoitgeslain.github.io/Visuo-haptic-Illusions-Toolkit/classVHToolkit_1_1Redirection_1_1WorldRedirection_1_1Razzaque2001Curvature.html).
* methods for combining the above-mentioned components ([Razzaque2001Hybrid](https://benoitgeslain.github.io/Visuo-haptic-Illusions-Toolkit/classVHToolkit_1_1Redirection_1_1WorldRedirection_1_1Razzaque2001Hybrid.html), including 
    - summation, possibly with ad-hoc weights for each component,
    - maximization (only the largest component by absolute value is taken into account),
    - any other $\mathbf R^3 \to \mathbf R$ function given programmatically.
* [translational scaling (Steinicke et al.)](https://benoitgeslain.github.io/Visuo-haptic-Illusions-Toolkit/classVHToolkit_1_1Redirection_1_1WorldRedirection_1_1Steinicke2008Translational.html). Constant gains are applied to real user movements.
* [world warping (Azmandian et al.)](https://benoitgeslain.github.io/Visuo-haptic-Illusions-Toolkit/classVHToolkit_1_1Redirection_1_1WorldRedirection_1_1Azmandian2016World.html). A gain is applied to the user's head rotation.
* [tools for resetting the redirection](https://benoitgeslain.github.io/Visuo-haptic-Illusions-Toolkit/classVHToolkit_1_1Redirection_1_1WorldRedirection_1_1ResetWorldRedirection.html) or [applying none](https://benoitgeslain.github.io/Visuo-haptic-Illusions-Toolkit/classVHToolkit_1_1Redirection_1_1WorldRedirection_1_1NoWorldRedirection.html).




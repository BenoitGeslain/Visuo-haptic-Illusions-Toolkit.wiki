# World Redirection

World redirection manipulates the virtual environment around the user, usually so as to control her position and orientation in physical space. A world redirection effect typically comprises two parts:
* a list of redirection targets together with a target selection strategy,
* a redirection technique.

## Target selection strategies

The following strategies are available to World Redirection users.

* no steering. The user is not redirected.
* steering towards a center. The user is redirected towards a fixed location (the first given target).
* steering towards an orbit. The user is redirected towards a circular orbit centered at the first given target [REF].
* steering towards multiple targets. At all times, the active target is the closest to the user.
* steering in a given direction.

## Redirection techniques

Once a direction is chosen, a redirection technique can be applied. Implemented techniques include:

* the three redirection components in Razzaque et al., which are:
    - a constant rotational redirection over time,
    - rotational redirection proportional to the user's rotational amplitude. Rotations towards the target direction (resp. away from it) are amplified (resp. attenuated) by constant multiplicative factors.
    - rotational redirection proportional to the curvature radius of the user's spatial trajectory.
* methods for combining the above-mentioned components, including 
    - summation, possibly with ad-hoc weights for each component,
    - maximization (only the largest component by absolute value is taken into account),
    - any other $\mathbf R^3 \to \mathbf R$ function given programmatically.
* translational scaling (Steinicke et al.). Constant gains are applied to real user movements.
* world warping (Azmandian et al.). A gain is applied to the user's head rotation.
* tools for resetting the redirection or applying none.




#  Hand Redirection

The following approaches to hand redirection are implemented.

* [Translational shift, by Han et al.](https://benoitgeslain.github.io/Visuo-haptic-Illusions-Toolkit/classVHToolkit_1_1Redirection_1_1BodyRedirection_1_1Han2018TranslationalShift.html), ([paper](https://doi.org/10.1109/TVCG.2018.2794659))
* [Interpolated reach, by Han et al.](https://benoitgeslain.github.io/Visuo-haptic-Illusions-Toolkit/classVHToolkit_1_1Redirection_1_1BodyRedirection_1_1Han2018InterpolatedReach.html), ([paper](https://doi.org/10.1109/TVCG.2018.2794659))
* [Body warping, by Azmandian et al.](https://benoitgeslain.github.io/Visuo-haptic-Illusions-Toolkit/classVHToolkit_1_1Redirection_1_1BodyRedirection_1_1Azmandian2016Body.html), ([paper](https://doi.org/10.1145/2858036.2858226))
* [Sparse haptic, by Cheng et al.](https://benoitgeslain.github.io/Visuo-haptic-Illusions-Toolkit/classVHToolkit_1_1Redirection_1_1BodyRedirection_1_1Cheng2017Sparse.html), ([paper](http://doi.acm.org/10.1145/3025453.3025753))
* [Polynomial redirection, by Geslain et al.](https://benoitgeslain.github.io/Visuo-haptic-Illusions-Toolkit/classVHToolkit_1_1Redirection_1_1BodyRedirection_1_1Geslain2022Polynom.html), ([paper](https://doi.org/10.1145/237091.237102))

In either of these approaches, real and virtual targets are defined prior to the experiment, however, they can be changed during play mode, Be sure that the user is not being redirected when changing target to avoid instant redirection, see [IsRedirecting() function](https://benoitgeslain.github.io/Visuo-haptic-Illusions-Toolkit/classVHToolkit_1_1Redirection_1_1BodyRedirection_1_1BodyRedirection.html#a96bd6454a761c45bfa6b1df668a02554). The user's hand (or other tracked body part) is then redirected as it approaches the targets.

That is, a certain amount of redirection is applied to the real hand position to obtain the virtual hand position. Said redirection is a fraction of the real-to-virtual target distance, or in vector terms:
```math
\overrightarrow{H_{r}H_{v}} = \alpha \cdot \overrightarrow{T_r T_v},$$
```
where the technique-dependent parameter $\alpha$ converges to $1$ as the user's hand reaches its actual target. Namely, $\alpha$ is defined as follows:

* Translational shift:  $1$;
* Interpolated reach: $\max \left(1 - \frac {|H_rT_r|} {|OT_r| + \beta}, 0\right)$;
* Body warping: $\frac{\overrightarrow{OT_r} \cdot \overrightarrow{OH_r}}{|OT_r|^2}$, clamped to $(0,1)$;
* Sparse haptic: $\frac{|OH_r|}{|OH_r| + |H_rT_r|}$;
* Polynomial redirection: $f(|H_rT_r|)$, where $f$ is a degree-2 polynomial.



##  Pseudo-haptic

The following pseudo-haptic effects are also implemented.

* The [swamp illusion of Lécuyer et al.](https://doi.org/10.1109/VR.2000.840369) Within a set square domain, the user's hand movements are slowed/accelerated down by a constant ratio, suggesting a milieu that resists/encourages movement.
* The [pseudo-haptic weight effect of Samad et al.](https://doi.org/10.1145/3290605.3300550) Gains applied to the user's hand movements suggest that the hand is accelerated downwards by a virtual weight.

## 3D Interpolation

[Work in progress on Redirected Touching (Kohli)]
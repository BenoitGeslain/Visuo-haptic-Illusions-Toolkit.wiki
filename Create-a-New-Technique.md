We describe how to create a new technique and call upon it in Unity.

## Creating the Technique Class

The Toolkit contains Script Templates for Body Redirection (hand redirection, pseudo-haptic and 3D interpolation) and World Redirection techniques. This allows to add techniques without needing to modify the `Techniques.cs` files directly (e.g. [Body Redirection Techniques](https://github.com/BenoitGeslain/Visuo-haptic-Illusions-Toolkit/blob/main/Visuo-haptic%20Toolkit/Assets/Visuo-Haptic%20Toolkit/Scripts/Redirection/Body%20Redirection/Techniques.cs)).

Either right-click in the project view or access the `Assets` menu in the top menu bar. Then select `Create/VR Illusions Toolkit`, you can then select the technique as shown below:

![Screenshot 2024-04-08 110041](https://github.com/BenoitGeslain/Visuo-haptic-Illusions-Toolkit/assets/16785465/91bb6c8d-92c6-4783-aaee-8587bc0a1b1d)

## Implementing the Technique

Inside the created file, you will find the class named after the file name inheriting `BodyRedirectionTechnique` or `WorldRedirectionTechnique`. It contains the `Redirect` function that will get called at every frame computed by Unity. To access GameObjects from the scene, use the record class `Scene` that is given as a parameter of `Redirect`. To access all tracked variables see [the documentation](https://benoitgeslain.github.io/Visuo-haptic-Illusions-Toolkit/namespaceVHToolkit_1_1Redirection.html#aa3ec964b2baf3fc23c0b779c89dafea1). If you need to expand on the `Scene` class and add other variables, you can do so and they will show up on the interface (see section [#Adding Custom Variables in Scene.cs](https://github.com/BenoitGeslain/Visuo-haptic-Illusions-Toolkit/wiki/Adding-Custom-Variables-in-Scene.cs)).

## Expose your Technique

First, add an enumerator value inside the file [Assets/Visuo-Haptic Toolkit/Scripts/Redirection/Interaction.cs](https://github.com/BenoitGeslain/Visuo-haptic-Illusions-Toolkit/blob/main/Visuo-haptic%20Toolkit/Assets/Visuo-Haptic%20Toolkit/Scripts/Redirection/Interaction.cs). For a Body Redirection technique, the enumerator should look something like:

```C#
public enum BRTechnique {
	None,
	Reset,
	...,
	YourTechniqueNameHere,
	...
}
```

This allows to show the entry in the redirection technique field of the redirection class inspector inside Unity. The order in which the choice appears in this list is the same as inside the inspector.

The last step is to call the constructor of this technique. In the `UpdateTechnique()` function in the class [`BodyRedirection`](https://github.com/BenoitGeslain/Visuo-haptic-Illusions-Toolkit/blob/main/Visuo-haptic%20Toolkit/Assets/Visuo-Haptic%20Toolkit/Scripts/Redirection/Body%20Redirection/BodyRedirection.cs) or [`WorldRedirection`](https://github.com/BenoitGeslain/Visuo-haptic-Illusions-Toolkit/blob/main/Visuo-haptic%20Toolkit/Assets/Visuo-Haptic%20Toolkit/Scripts/Redirection/World%20Redirection/WorldRedirection.cs), as follows: 

```C#
private void UpdateTechnique() {
	techniqueInstance = _technique switch {
		BRTechnique.None => new NoBodyRedirection(),
		BRTechnique.Reset => new ResetBodyRedirection(),
		...,
		BRTechnique.YourTechniqueNameInEnumerator => new YourTechniqueClassName(),
		...,
		_ => null
	};
}
```

Your technique can now be seen and used inside the redirection script.

### Adding Custom Variables in `Scene.cs`

In most cases, simply adding the variable as a member of the scene such as a Transform or a GameObject is enough. Do note that some extra steps are needed for logging the variable to a file or socket (see [#XXX](TODO).

In some cases, it is necessary to store the previous value(s) or to get the value from another script. In such cases, calculations and calls to other scripts should be performed inside the `LateUpdate()` function. 






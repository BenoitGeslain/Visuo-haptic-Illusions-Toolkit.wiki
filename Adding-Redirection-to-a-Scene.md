This page describes how to set up a redirection illusion in Unity using the prefabs we provided and set it up to work with different VR SDKs.

## Importing Prefabs
Go to the prefabs folder of the toolkit ([/Assets/Visuo-haptic Toolkit/Prefabs](https://github.com/BenoitGeslain/Visuo-haptic-Illusions-Toolkit/tree/main/Visuo-haptic%20Toolkit/Assets/Visuo-Haptic%20Toolkit/Prefabs)). From the Redirection folder, drag onto your scene the redirection prefab that fits your need. Import the prefab from your VR provider, in this case, we will use the OVRCameraRig from Meta XR with [hand tracking](https://developer.oculus.com/documentation/unity/unity-handtracking/).
You should get a hierarchy like the following.

![Screenshot 2024-04-05 113555](https://github.com/BenoitGeslain/Visuo-haptic-Illusions-Toolkit/assets/16785465/585e3913-3177-4a5e-825d-a7bbee648e6c)

## Populating the Prefabs
From there, you need to drag and drop the user limbs data (always necessary even if you are using a world redirection technique - see XXXX), select a redirection technique and a numerical parameters object from the one provided or your own.

You should see more variables being shown below the parameters. They are the relevant object information (physical and virtual targets for hand redirection for example) and the technique parameters that are used for the technique you selected. Here is an example using the "Toolkit Body Redirection" prefab and the Meta XR "OVRCameraRig".

![image](https://github.com/BenoitGeslain/Visuo-haptic-Illusions-Toolkit/assets/16785465/0e47c780-7088-4854-9055-0e670fdab289)

In this state, the user's virtual hand is redirected linearly ([Han et al., 2018], see [Hand Redirection](Body‐Hand-Redirection)) from the origin to the virtual target when the user's physical hand reaches for the physical target.

### Set up Multiple Physical Limbs
This is useful if you want the user to use both hands or if you have more information than the hand position like wrist, elbow...
Simply add a row of physical limb in the "User Limbs" variable of the main component, assign the tracked object to it and set the avatar accordingly in the virtual limb array.

### Using the Toolkit with Various VR SDKs
We cover Two SDKs here : the Meta XR and OpenXR. You should be able to adapt what we describe here for other SDKs.

#### Meta XR
We set all our examples using the hand tracking functionality described [here](https://developer.oculus.com/documentation/unity/unity-handtracking/). For hand redirection, to properly redirect the user's hands and have both a visual redirection and collisions, you need to assign 2 GameObjects for each physical hand. The physical hand is tracked by the OVRCameraRig/TrackingSpace/RightHandAnchor, the visual hand location is set by OVRCameraRig/OVRInteraction/OVRHands/(Left|Right)Hand/HandVisuals(Left|Right)/OVR(Left|Right)HandVisual/OculusHand_(L|R) and the collisions use OVRCameraRig/TrackingSpace/(Left|Right)HandAnchor/OVRHandPrefab.
For world redirection, setting up the hands is essential but you also need to set the physical and virtual head. The physical head is OVRCameraRig/TrackingSpace/CenterEyeAnchor and the virtual head can be any regular Unity camera. Note that you cannot disable the camera component attached to CenterEyeAnchor since the SDK will reenable it on Play Mode. A quick hack consists in changing the display output of this camera from 1 to 8 for example.

#### OpenXR
TODO
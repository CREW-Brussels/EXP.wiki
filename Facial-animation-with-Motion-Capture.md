## Live Link facial animation 

### Plugins: 

Live Link

Metahuman (if Metahumans will be used)

Apple ARkit

Apple ARkit face support

### Enabling Live Link:

On iPhone —> Live Link app —> turn on Live Link ARkit —> Streaming Live Link settings —> IP address of your computer’s network 

In UE5 —> Window —> Virtual Production —> live link —> check if finds iPhone (when iPhone sees your face in front of the camera)

### For Metahumans:

In Metahuman BP —> switch on Use ARkit face + ARkit Face Subj (iPhone)

  

**!!** Metahumans rely on **curves, control rig, and bone-based deformations** – _instead of morph targets._

### For other characters:

Character requirements:

**52 blendshapes (morph targets)**: 

  

1. To create the shape keys, [faceit](https://blendermarket.com/products/faceit) addon for Blender can be used for the standards of ARkit.

In general, the names should be as follow: [https://developer.apple.com/documentation/arkit/arfaceanchor/blendshapelocation](https://developer.apple.com/documentation/arkit/arfaceanchor/blendshapelocation) 

If they need to be renamed (in UE5), follow [this video](https://youtu.be/bFVMd7pMb3k?feature=shared&t=370).

1. Include the morph targets in the UE5 import window + check if they work in the skeletal mesh. 
2. In Skeletal mesh of the BP instance, check Update Animation in Editor
3. Create ABP
4. In Anim Graph, add Live Link Pose (iPhone) and connect to Output Pose. In Event Graph, add Evaluate Live Link Frame (iPhone + basic role).
5. Test with the Live Link App.
6. (Optional) Add Live Link Skeletal Animation component to the BP.

  

To be sure that your workflow is correct, repeat it with [https://polywink.com/en/15-facial-animation-for-iphone-x.html](https://polywink.com/en/15-facial-animation-for-iphone-x.html) – this one is especially prepared for ARkit.

  

## Faceit for ARkit

[https://faceit-doc.readthedocs.io/en/latest/](https://faceit-doc.readthedocs.io/en/latest/) 

### Geometry Preparation

Requirements:

1. _Position & Orientation_ The character has to be placed in the center of the scene (X,Y) and face the -Y direction. The height (Z) doesn't matter.

  

* * *

  

1. _Face Geometry_ The character has to have a main face mesh (skin). This mesh should consist of a connected surface. In other words, all vertices in the face should be connected by edges. (Other facial parts, like teeth, tongue, eyeballs, hair, etc. do not need to be connected and can also be part of the same object.)

  

Best Practices

1. _Neutral Expression_ The character should be modeled in a neutral expression (Eyes open, mouth shut).

  

* * *

  

1. _Mirror Modifiers_ can lead to problems in the rigging process. You should consider to apply them. Note, applying a modifier fails when there are shape keys on the mesh. Check out the [Apply Modifiers (with shape keys)](https://faceit-doc.readthedocs.io/en/latest/utils/#apply-modifier-with-shape-keys) operator to keep your shape keys safe.

  

* * *

  

1. _Surface Deform Modifiers_ should be applied or disabled. (see 2)

  

* * *

  

1. _Animations_ The character should not be animated when starting the rigging process. It is no problem if the objects are already attached to a body rig. If so, simply put the armature to Rest Position in Armature settings. This will suppress the animation. Alternatively, add a fake user to the action and remove it until you are done with rigging.

  

* * *

  

1. _Clean Topology_ As Faceit involves regular rigging and animation workflows it is important to present clean topology with nice edge flow. You should present clean geometry, without double vertices and similar artefacts. You can find a lot of recources on good facial topology. [Here is one of them.](http://wiki.polycount.com/wiki/FaceTopology)

### Setup

[https://faceit-doc.readthedocs.io/en/latest/setup/](https://faceit-doc.readthedocs.io/en/latest/setup/) 

1. Select mesh and click Register Face Objects
2. To check for geometry errors, click Check Geometry. If there is not one single connected surface (like in the 3D scan), there will be a warning message.
3. Add Existing Rig in the empty field, if available.
4. Assign vertex groups. Face Main is _mandatory_.

### Landmarks

[https://faceit-doc.readthedocs.io/en/latest/landmarks/](https://faceit-doc.readthedocs.io/en/latest/landmarks/) 

1. Place the landmarks and adjust to the shape
<img width="683" height="806" alt="_q15dZL3" src="https://github.com/user-attachments/assets/67777c21-2622-409f-ae45-9906b20a87d2" />


1. Project landmarks and adjust


<img width="589" height="794" alt="GH7mt8lN" src="https://github.com/user-attachments/assets/5624f4ac-e3b1-4ed9-ab82-c49b78607f8b" />

1. Check from all sides. If not sure, consult the [documentation link](https://faceit-doc.readthedocs.io/en/latest/landmarks/).
2. Manually or automatically define eyes. In the case of Wieke, manual is needed since there are no vertex groups for the eyes.

### Rigging

[https://faceit-doc.readthedocs.io/en/latest/rigging/](https://faceit-doc.readthedocs.io/en/latest/rigging/) 

1. Generate FaceIt Rig

<img width="393" height="566" alt="q2ykXhaD" src="https://github.com/user-attachments/assets/f83cd54c-74c4-461e-8200-9d559e87f67c" />


1. Go back to Landmarks if some stuff is off
2. Bind with preset settings

### Expressions

[https://faceit-doc.readthedocs.io/en/latest/create-expressions/](https://faceit-doc.readthedocs.io/en/latest/create-expressions/) 

1. Load ARkit Expressions
2. Check expressions to see if any changes are needed to the mesh or landmarks or expressions themselves
3. [Edit expressions](https://faceit-doc.readthedocs.io/en/latest/expressions/) 
4. When happy, [Bake](https://faceit-doc.readthedocs.io/en/latest/bake/) the expressions into Shape Keys.

### Export and test with Live Link!

Follow the steps from the first page.

<img width="332" height="361" alt="JllkcLC0" src="https://github.com/user-attachments/assets/44d5cd4d-e419-49a9-a534-c9ee3964e7e8" />
<img width="360" height="357" alt="I0dQj00R" src="https://github.com/user-attachments/assets/c549f667-730e-433b-a1a3-570a6e7c6dff" />

First, import the prefabs from the unity package into your unity project.
_The package will be updated when more attachments will be added._

**Adding the prefabs to the correct places in the hierarchy:**
* Place the "Attachments" and the "SightPos" prefabs inside of the root of the weapon (top Gameobject in the hierarchy).
* Place the "SilencerPos" prefab inside the "Position These Objects" gameobject that all weapons should already have.
* Lastly, position the "SilencerPos" and "SightPos" prefabs to the desired position. **(Remove the "SightModel" object from the "SightPos" prefab after you're done positioning the sight.)**
***

**Choosing the attachments compatible with the weapon:**
* Inside of the "Attachments" prefab there are *`currently`* 2 categories for attachments, Barrel and Sights.
Delete the Gameobjects of the attachments you don't want in those 2 categories or leave them all if you want all of them supported.
***

**Adding sounds for silencer**
If your weapon supports a silencer you need to add a sound for the silenced version:
* In the "SilencerPos" prefab there is an Audio Source component. Put your sound into the "Audio Resource" inside that component.
***

**If your weapon is a pistol / the sight is moving with the slide of the gun:**
* Make sure the object that the sight moves with is called "slide". This object can be anywhere in the hierarchy but it needs to be named that.
***

**Then just go test it out and adjust the positions if they aren't perfect the first try.**
# Leash Anchors
You can optionally override the placement of the leash on both the pet and master side, this allows you to specially setup the leash position where you'd like it, like let's say on a collar or otherwise. These anchors automatically override the bone selection.

This does require a touch more setup on the avatar, but it's pretty straight forward.

## Setting up the anchors
1. Create a GameObject on your avatars root named either TWLPetAnchor or TWLMasterAnchor, you can also add both if you'd like to override both. These should be in the same spot as your avatars meshes.
1. Add a Parent Constraint component to the newly cre1. ated GameObjects.
1. Position the GameObjects where you would like the leash to be attached to.
1. Add a new Constraint Source and select the closest bone to your anchor GameObject
1. Press the Activate button on the Parent Constraint component
1. You should now be ready to use your new anchor points!

# AV3 Parameter Integrations
Getting started with the AV3 parameter integrations is pretty easy, just add the parameters you wish to use to your avatar's parameter file and then TW will drive them when appropriate
### TWGag
TWGag is enabled when your master enables the pet gag toggle
### TWCollar
TWCollar is enabled when you are a pet
### TWMaster
TWMaster is enabled when you are a master
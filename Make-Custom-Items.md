# Requirements
The list below are the requirements to make your own custom items:
* Godot 3.x
* The .obj model you want to import
* The CustomItems folder in the game's directory

# Instructions
Below are the steps to follow to make your own custom item to add to the game:
1. Launch Godot 3.x with any project
2. Make a new RigidBody node and name it anything
3. Import the .obj into the node and center it to 0, 0, 0
4. Select the mesh and select the 1 of the following highlighted options:<br />
<img src="https://user-images.githubusercontent.com/115921723/196308435-142cf6e4-9aab-4790-802f-2941dfcc1dc7.png" width="35%" height="35%"> <br /> which will automatically create a collision for the object (Use the multiple option for complex meshes and simple for basic meshes)
5. Apply any textures to the mesh you want (Not needed)
6. Save the node as the item name which should look like: ItemName.tscn
7. Goto the game's CustomItems folder and copy the ItemName.tscn file to that folder
8. Load the game and you should be able to switch to the item and spawn it in

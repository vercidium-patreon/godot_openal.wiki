## Setup

To add this plugin to your existing Godot project, run `git submodule add git@github.com:vercidium-patreon/godot_openal.git` in the `addons` folder in your project. You should see the `godot_openal` folder here:

<img width="389" height="152" alt="A screenshot of the projects > my_godot_project > addons folder, with a godot_openal folder inside" src="https://github.com/user-attachments/assets/3126255d-8b77-4dfc-822c-79f3d93661df" />

## Sound Loading

Next, go to Project > Project Settings and add a new `custom` `string` setting called `audio/default_path.custom`:

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/63192b44-8973-4b22-ad4f-e2c5bece41d8" />

Set its value to the folder that contains all your audio assets, e.g. `res://audio`, `res://sounds`, etc. When you run your project, the `OpenALManager` node will iterate over every file in this folder (and its sub-folders) and buffer them to OpenAL on background threads.

## ALManager Node

Right click your `Main` node and select `Add Child Node`. Search for `AL` and create an `ALManager` node:

<img width="1050" height="427" alt="image" src="https://github.com/user-attachments/assets/f9b2bdca-6a3a-4c74-ada7-35d0a67d1f39" />

This node has many global settings you can customise, e.g. output device, master volume, HRTF, sample rate, etc. Also at runtime it will automatically set the listener position/pitch/yaw to the value of `GetViewport().GetCamera3D()`.

## ALSource3D Node

To play a sound, add an ALSource3D node to your scene. In this example, each enemy instance will have its own Shoot and Destroy sounds:

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/1ee39df7-4192-4d8a-9108-224d84fc9979" />

Then set the Sound Name property on the ALSource3D node to the path relative to your root audio path, e.g. `res://audio/enemy/shoot.ogg` becomes `enemy/shoot.ogg`.

The 3D position of the sound will automatically match the 3D position of its parent 3D node.

To play the sound, call its `.Play()` function:

```gdscript
@onready var shoot_sound = $ShootSound

shoot_sound.Play()
```

You can also wait for a sound to finish playing. The example below plays a sound plays when an enemy dies, then awaits it before invoking `queue_free()`:

```gdscript
func destroy():
    destroy_sound.Play()
	
    # Wait for the destroy sound to finish before freeing the node
    await destroy_sound.Finished

    queue_free()
```

For sounds that your own player makes - e.g. gunshots and footsteps - enable the `Relative` property on the `ALSource3D`. This will disable spatialisation and play the sounds at your listener's position. It will still be affected by reverb.
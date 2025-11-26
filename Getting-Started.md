To add this plugin to your existing Godot project, run `git submodule add git@github.com:vercidium-patreon/godot_openal.git` in the `addons` folder in your project. You should see the `godot_openal` folder here:

<img width="389" height="152" alt="A screenshot of the projects > my_godot_project > addons folder, with a godot_openal folder inside" src="https://github.com/user-attachments/assets/3126255d-8b77-4dfc-822c-79f3d93661df" />

Next, go to Project > Project Settings and add a new `custom` `string` setting called `audio/default_path.custom`:

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/63192b44-8973-4b22-ad4f-e2c5bece41d8" />

Set its value to the folder that contains all your audio assets, e.g. `res://audio`, `res://sounds`, etc. When you run your project, the `OpenALManager` node will iterate over every file in this folder (and its sub-folders) and buffer them to OpenAL on background threads.

TODO:
- ALManager node (add one to your scene root)
- ALSource3D nodes (for each sound)
- Properties, customisation, code
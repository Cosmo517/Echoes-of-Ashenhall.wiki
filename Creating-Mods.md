# Creating the Mod Structure

To start creating a mod, you must have the following folder structure. This is how the engine will parse your mod, find levels, find dialogue (referenced as "scenes"), dungeons, mobs, and your lua scripts. Below is an example of the format required.

* The following file & folder names must be the same as the example:
  * dungeons
  * mobs
  * story
  * levels
  * mod.json

<pre>
mod_name_here
├─ dungeons
│  ├─ dungeon_name_here_1
│  │  └─ dungeon.json
│  └─ dungeon_name_here2
│     ├─ dungeon.json
│     └─ dungeon_gen.lua
├─ mobs
│  └─ mob_1
│     └─ mob.json
├─ mod.json
└─ story
   └─ levels
      ├─ level_name_here
      │  ├─ intro.json
      │  └─ test_scene.json
      └─ level_name_here
         └─ end.json
</pre>

# Creating your first set of scenes
Start by navigating to your mods story/levels directory. The engine navigates between scenes by following a "level" and "scene_id" format. To start, create a folder with the level name of your choosing. For our example, we will reference this folder as `level_1`. Next, inside the `level_1` folder, create a JSON file with the name of your choosing. For our example, we will use `intro.json`. You should have the following structure inside your `story` folder:

<pre>
levels
└─ level_1
   └─ intro.json
</pre>

Let's add some JSON to our level now to allow the engine to parse it. Below is an example JSON for our intro.json file.
```json
{
    "scene_id": "mod_name:intro",
    "level": "1",
    "text": "Text that will display to the user before the choices appear",
    "choices": [
        {
            "text": "Continue Story",
            "action": {
                "type": "story",
                "next_level": "level_1",
                "next_scene": "mod_name:test_scene",
                "set_flags": { "scene_progress": true }
            }
        },
        {
            "text": "Go to Dungeon",
            "action": {
                "type": "enter_dungeon",
                "dungeon_id": "mod_name:vault"
            }
        }
    ]
}
```

The example above showcases how to create a transition to another scene, as well as transition to a dungeon sequence. Please note that the dungeon choice format may change in the future.

It is recommended that you prefix scene_id's, next_scene, and dungeon_id with the name of your mod, followed by a colon. for example `myMod:intro`. The engine will automatically add this prefix, but it is still good to add it. This will also allow you (in the future), to use or transition to another mods scenes.

* Below is an explanation of the keys, the type, and if they are required or optional
  * scene_id
    * Required and unique
    * type: string
    * Used to denote and keep track of the scenes in your mod. The scene_id must be a unique value within your mods scene_ids.
  * level
    * Optional
    * type: string
    * Used to denote what "level" we are on. Currently optional as its not in use, but may be required in the future.
  * text
    * Required
    * type: string
    * This is the dialogue that is displayed to the user before the choices are shown
  * choices
    * Required
    * type: array
    * At least one choice is needed in this array to move the scene forward. This is a list of all the possible choices the user may choose.


* Below explains the what the keys in the "choices" key does.
  * text
    * Required
    * type: string
    * The text displayed for the choice
  * action
    * Required
    * type: string
    * This is what will occur when the choice is selected

* Below explains what the keys in "action" do
  * type
    * 
  * next_level
  * next_scene
  * set_flags
  * dungeon_id

# Creating your first dungeon

# Scripting for your dungeon

Feature is complete but lacks polish. Documentation will be provided once the feature is more polished.

# Creating your first mob

Feature is not yet complete. Documentation will be added once the feature is ready.
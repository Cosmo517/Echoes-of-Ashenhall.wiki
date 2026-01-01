# Creating the Mod Structure

To start creating a mod, you must have the following folder structure. This is how the engine will parse your mod, find levels, find dialogue (referenced as "scenes"), dungeons, mobs, and your lua scripts. Below is an example of the format required.

* The following file & folder names must be the same as the example:
  * dungeons
  * mobs
  * story
  * levels
    * levels currently have to be broken down as level_<number> to be read and to handle transitions. If you wish to only use 1 folder, simply create a folder named `level_1` in the the `story/levels` directory (`story/levels/level_1`) and put all your scene.json files in there.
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
      ├─ level_1
      │  ├─ intro.json
      │  └─ test_scene.json
      └─ level_2
         └─ end.json
</pre>

# Creating your first set of scenes

# Creating your first dungeon

# Scripting for your dungeon

Feature is complete but lacks polish. Documentation will be provided once the feature is more polished.

# Creating your first mob

Feature is not yet complete. Documentation will be added once the feature is ready.
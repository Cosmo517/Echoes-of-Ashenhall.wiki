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
    "text": "Text that will display to the user before the choices appear",
    "choices": [
        {
            "text": "Continue Story",
            "action": {
                "type": "story",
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

## Main scene keys explained

<table border="1" cellpadding="6" cellspacing="0">
  <thead>
    <tr>
      <th>Key</th>
      <th>Required</th>
      <th>Type</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>scene_id</td>
      <td>Yes</td>
      <td>string</td>
      <td>
        Required and unique identifier for the scene.
        Must be unique within the mod.
      </td>
    </tr>
    <tr>
      <td>text</td>
      <td>Yes</td>
      <td>string</td>
      <td>
        Dialogue shown to the user before choices are displayed.
      </td>
    </tr>
    <tr>
      <td>choices</td>
      <td>Yes</td>
      <td>array</td>
      <td>
        List of possible choices. At least one choice is required
        to move the scene forward.
      </td>
    </tr>
  </tbody>
</table>

## Choices Keys Explained

<table border="1" cellpadding="6" cellspacing="0">
  <thead>
    <tr>
      <th>Key</th>
      <th>Required</th>
      <th>Type</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>text</td>
      <td>Yes</td>
      <td>string</td>
      <td>The text displayed for the choice.</td>
    </tr>
    <tr>
      <td>action</td>
      <td>Yes</td>
      <td>string</td>
      <td>Defines what occurs when the choice is selected.</td>
    </tr>
  </tbody>
</table>

## Action Keys Explained

<table border="1" cellpadding="6" cellspacing="0">
  <thead>
    <tr>
      <th>Key</th>
      <th>Required</th>
      <th>Type</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>type</td>
      <td>Yes</td>
      <td>string</td>
      <td>
        Determines the transition type.
        Valid values: <code>story</code>, <code>enter_dungeon</code>
      </td>
    </tr>
    <tr>
      <td>next_scene</td>
      <td>Story only</td>
      <td>string</td>
      <td>
        The <code>scene_id</code> to transition to when using
        a story-based action.
      </td>
    </tr>
    <tr>
      <td>set_flags</td>
      <td>No</td>
      <td>dict</td>
      <td>
        Not currently implemented.
        Intended for setting flags used in future logic or branching.
      </td>
    </tr>
    <tr>
      <td>dungeon_id</td>
      <td>Dungeon only</td>
      <td>string</td>
      <td>
        The <code>dungeon_id</code> the engine transitions to
        for dungeon-based actions.
      </td>
    </tr>
  </tbody>
</table>

# Creating your first dungeon
Now it's time to create your first dungeon. Inside your mod folder, create a directory called `dungeons`. Inside the `dungeons` directory will be all your dungeons you will create. It is recommended (but not necessary) to create a folder for each dungeon. For the example, we will create a dungeon called `catacombs`. Inside your folder, create a JSON file with any name you want. For our example we will use `dungeon.json`.

You should have the following structure:
<pre>
dungeons
└─ catacombs
   └─ dungeon.json
</pre>

The JSON is below:
```json
{
    "id": "base:catacombs",
    "name": "The Catacombs",
    "size": [20, 20],
    "mobs": { "base:spirit": 2 },

    "exit": {
        "type": "story",
        "next_scene": "base:test_scene"
    },

    "generator": {
        "type": "default"
    }
}
```

The tables below will explain what each key does, and if they are required, as well as their type
## Main dungeon keys explained

<table border="1" cellpadding="6" cellspacing="0">
  <thead>
    <tr>
      <th>Key</th>
      <th>Required</th>
      <th>Type</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>id</td>
      <td>Yes</td>
      <td>string</td>
      <td>
        Required and unique identifier for the dungeon. Must be unique within the mod.
      </td>
    </tr>
    <tr>
      <td>name</td>
      <td>No</td>
      <td>string</td>
      <td>
        This text (currently not in use) will be used to give an intro to the dungeon, or be displayed while the user is exploring it.
      </td>
    </tr>
    <tr>
      <td>size</td>
      <td>Yes</td>
      <td>array</td>
      <td>
        Used to denote the length/height of the dungeon
      </td>
    </tr>
    <tr>
      <td>exit</td>
      <td>Yes</td>
      <td>dict</td>
      <td>
        This will denote what will happen when the user reaches the exit square within the dungeon.
      </td>
    </tr>
    <tr>
      <td>generator</td>
      <td>Yes</td>
      <td>dict</td>
      <td>
        This is used to define how the dungeon gets generated.
      </td>
    </tr>
  </tbody>
</table>

## Exit subkeys Explained

<table border="1" cellpadding="6" cellspacing="0">
  <thead>
    <tr>
      <th>Key</th>
      <th>Required</th>
      <th>Type</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>type</td>
      <td>Yes</td>
      <td>string</td>
      <td>Used to tell the engine how to transition to the next scene or dungeon. Two values: <code>story</code> or <code>enter_dungeon</code></td>
    </tr>
    <tr>
      <td>next_scene</td>
      <td>Story only</td>
      <td>string</td>
      <td>Tells the engine what scene to transition to next</td>
    </tr>
    <tr>
      <td>dungeon_id</td>
      <td>Dungeon only</td>
      <td>string</td>
      <td>Tells the engine what dungeon to transition to next</td>
    </tr>
  </tbody>
</table>

## Generator Subkeys Explained

<table border="1" cellpadding="6" cellspacing="0">
  <thead>
    <tr>
      <th>Key</th>
      <th>Required</th>
      <th>Type</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>type</td>
      <td>Yes</td>
      <td>string</td>
      <td>
        Determines how the dungeon is generated. Either the default way implemented in the engine, or through user generation using the dungeon generation API.
        Valid values: <code>default</code>, <code>lua</code>
      </td>
    </tr>
    <tr>
      <td>script</td>
      <td>Lua generation only</td>
      <td>string</td>
      <td>
        This defines the path to the script for dungeon generation if <code>type</code> is set to <code>lua</code>
      </td>
    </tr>
  </tbody>
</table>

# Scripting for your dungeon

Feature is complete but lacks polish. Documentation will be provided once the feature is more polished.

# Creating your first mob

Feature is not yet complete. Documentation will be added once the feature is ready.
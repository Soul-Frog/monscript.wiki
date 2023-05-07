An autoload singleton is a node which automatically is loaded when the game starts. It has global scope, so any class can use whatever is in that node/script.

You can set up autoload singletons in the editor settings: 
![image](https://user-images.githubusercontent.com/5073877/236653765-d1153eb6-99ac-467f-b003-1a49006c034b.png)

As you can see, I've made 5. 

### Global

Global looks like this:

```GDScript
extends Node

const INT_MAX = 9223372036854775806
const INT_MIN = -9223372036854775807

var RNG = RandomNumberGenerator.new()

# change this to turn debug tool (debug_tool.tscn) functionality on/off
# also enables/disables the debug console
var DEBUG = true

# represents the result of a battle
enum BattleEndCondition {
	WIN, # the player on the battle
	LOSE, # the player lost the battle
	RUN, # player ran away from battle
	NONE # default/error condition; should be set before battle ends
}

func file_to_string(file_path):
	return FileAccess.open(file_path, FileAccess.READ).get_as_text()

func string_to_file(file_path, string):
	FileAccess.open(file_path, FileAccess.WRITE).store_string(string)

```

You can see it contains a few things.

* Constants such as INT_MAX and INT_MIN (which somehow don't exist in Godot by default, why?). DEBUG turns certain debugging functions on and off in the code - while we're working on the game, we can leave it to true; if we ever release a demo, it would be set to false.
* Global objects such as a RandomNumberGenerator that any class can use. This way classes don't need to make their own. They can just use Global.RNG.
* Enums which are used across multiple scenes.
* Utility functions that don't fit anywhere else. In this case I've got functions which read or write entire files.

### Player Data
```GDScript
# PlayerData stores global information about the player, such as the player's
# name, mon team, mon storage, and items.

extends Node

var team = []
var mon_storage = []

func _init():
	team = [MonData.createMon(MonData.MonType.MAGNETFROG, 5), MonData.createMon(MonData.MonType.MAGNETFROG, 5), MonData.createMon(MonData.MonType.MAGNETFROG, 5), MonData.createMon(MonData.MonType.MAGNETFROG, 5)]
```

PlayerData is pretty small right now, but it's sure to grow as we add more things that need to be tracked - such as the number of bits the player has, any bugs they have, and any other inventory items we end up creating.

Right now it just has a list for the player's current team and a list which will eventually be used for mon storage.

The init function is automatically called at startup and, for now, sets the player's team to a bunch of level 5 magnetFrogs.

### Game Data
```GDSCript
# Stores information about the game, such as story or other flags. 

extends Node

```

This one is literally empty, I just think it'll be useful later as a place to store things like "has the player done this?".

I'll talk about the Mon Data and Script Data in the next section, since they cover most of the mon and scripting implementations. 

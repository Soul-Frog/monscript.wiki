### MonData

MonData contains all the information needed to create and represent Mons.

```GDScript
# The base type (for example, magnetFrog) of a Mon instance.
# One MonBase exists for each type of mon. It is shared amongst all Mons of that type.
# For example, EACH magnetFrog Mon shares the magnetFrog MonBase.
# The MonBase stores information such as the sprites and base stats of a magnetFrog.
# These sprites and base characteristics can then be shared amongst all magnetFrog instances.
# MonBases are basically constants, so you should NEVER update the values here during gameplay.
class MonBase:
	var species
	var battle_scene # the scene that represents this mon in battle
	var default_script_path
	var attack0
	var attack64
	var defense0
	var defense64
	var health0
	var health64
	var speed0
	var speed64
	#todo: var special_action
	#todo: var passive_ability
	
	func _init(monSpecies, scene_in_battle, default_script_file_path,
		healthAt0, healthAt64, attackAt0, attackAt64, defenseAt0, defenseAt64, speedAt0, speedAt64):
		self.species = monSpecies
		self.battle_scene = scene_in_battle
		self.default_script_path = default_script_file_path
		self.health0 = healthAt0
		self.health64 = healthAt64
		self.attack0 = attackAt0
		self.attack64 = attackAt64
		self.defense0 = defenseAt0
		self.defense64 = defenseAt64
		self.speed0 = speedAt0
		self.speed64 = speedAt64
	
	# functions to determine a mon's stat value for a given level
	func health_for_level(level):
		return int((float(level) / MAX_LEVEL * (health64 - health0)) + health0)
	
	func attack_for_level(level):
		return int((float(level) / MAX_LEVEL * (attack64 - attack0)) + attack0)
		
	func defense_for_level(level):
		return int((float(level) / MAX_LEVEL * (defense64 - defense0)) + defense0)
		
	func speed_for_level(level):
		return int((float(level) / MAX_LEVEL * (speed64 - speed0)) + speed0)
```

I think the comment explains it well enough.
A mon has these stats:
* Attack - base damage dealt with attacks
* Defense - base damage reduction from attacks (right now, mons still take attack-defense damage)
* Speed - amount of AP gained each tick of battle (how quick this mon gets turns)
* Health
All magnetFrogs share the same 'base' stats at any given level. All level 5 magnetFrogs have identical stats. You can get this 'magnetFrog level 5 stat' by using the functions here, which linearly interpolates what a stat should be given the level 0 value and level 64 value.

MonBases are defined as globals:
```GDScript
# List of MonBases, each is a static and constant representation of a Mon's essential characteristics
var _MAGNETFROG_BASE = MonBase.new("magnetFrog", "res://battle/mons/magnetfrog.tscn", "res://monscripts/attack.txt", 
	40, 200, 10, 100, 5, 50, 6, 20)
var _MAGNETFROGBLUE_BASE = MonBase.new("magnetFrogBLUE", "res://battle/mons/magnetfrogblue.tscn", "res://monscripts/attack.txt",
	40, 200, 10, 100, 5, 50, 6, 20)
```

All Mons share a MonBase, but each individual Mon is their own object:

```GDScript
# Represents an actual Mon in the game, in the player's party or in an overworld formation
class Mon:
	var base
	var level
	var nickname
	var xp
	var monscript
	
	func _init(mon_base, starting_level, mon_nickname = ""):
		self.base = mon_base
		self.level = starting_level
		self.xp = 0
		self.monscript = ScriptData.MonScript.new(Global.file_to_string(mon_base.default_script_path))
	
	func get_name():
		if nickname == "":
			return base.species
		return nickname
	
	func get_species():
		return base.species
	
	func get_battle_scene():
		return base.battle_scene
	
	func get_max_health():
		return base.health_for_level(level)
	
	func get_attack():
		return base.attack_for_level(level)
	
	func get_defense():
		return base.defense_for_level(level)
	
	func get_speed():
		return base.speed_for_level(level)
	
	# adds XP and potentially applies level up
	func gain_XP(xp_gained):
		xp += xp_gained
		while xp >= MonData.XP_for_level(level + 1):
			xp -= MonData.XP_for_level(level + 1)
			level += 1
```

A helper function is provided to make new mons:

```GDScript
enum MonType
{
	NONE, MAGNETFROG, MAGNETFROGBLUE
}

func createMon(montype, level):
	assert(montype != MonType.NONE)
	
	match montype:
		MonType.MAGNETFROG:
			return Mon.new(_MAGNETFROG_BASE, level)
		MonType.MAGNETFROGBLUE:
			return Mon.new(_MAGNETFROGBLUE_BASE, level)
	
	assert(false, "Missing case in createMon match statement!")
```

This is a bit clunky but has to be done this way so that we have an enum representing mons, which can be used to set enemy mon formations for overworld encounters from the editor.

### ScriptData

ScriptData stores information about the scripts used in battle. Every Mon has a MonScript - right now, they automatically load whatever the default script is for their MonBase - in the future the player will be able to modify the scripts and have a unique Script object per mon. And we will be able to set unique MonScripts for overworld encounters as well.

Throughout all the code below, there will be as_string() and _from_string() functions - these either return the script represented as a string, or parse a string into a script. 

For example the current default script looks like this:

![image](https://user-images.githubusercontent.com/5073877/236654105-55e8891d-655e-4a5a-8945-24fe178228c3.png)
```
START
IfAlways DoAttack ToRandomFoe
END
```

So you could read that file as a string and then create a new MonScript with it, or you could turn a Script you already have into a similarly formatted string and write that to a file.

```GDScript
class MonScript:
	var lines
	
	func _init(string):
		lines = []
		_from_string(string.strip_edges())
	
	func execute(mon, friends, foes, animator):
		for line in lines:
			if await line.try_execute(mon, friends, foes, animator):
				return
	
	func as_string():
		var string = "%s%s" % [SCRIPT_START, LINE_DELIMITER]
		for line in lines:
			string += "%s%s" % [line.as_string(), LINE_DELIMITER]
		string += SCRIPT_END
		return string
	
	func _from_string(string):
		# break into lines
		var line_strings = string.split(LINE_DELIMITER)
		assert(len(line_strings) > 1, "No lines in script")
		assert(line_strings[0] == SCRIPT_START, "Invalid script start")
		assert(line_strings[len(line_strings)-1] == SCRIPT_END, "Invalid script end")
		
		# parse each line
		for line_string in line_strings:
			line_string = line_string.strip_edges() #be a little lenient with whitespace
			if line_string == SCRIPT_START or line_string == SCRIPT_END:
				continue
			lines.append(Line.new(line_string))
```

When a MonScript is created, the _init function requires you to pass in a string representing that script. It then parses that string into a script line by line.

We can see in the execute function that when a Mon executes their script (when they take an action in battle), the script just goes line by line and attempts to execute each line, stopping once a line has succeeded. 

Each Line in a script is represented by a separate Line object:
```GDScript
class Line:
	var ifBlock
	var doBlock
	var toBlock
	
	func _init(string):
		# break into blocks
		var block_strings = string.split(BLOCK_DELIMITER)
		assert(len(block_strings) == 3, "Parsed line does not have exactly 3 blocks")
		
		# pull out the 3 blocks
		var if_block_string = block_strings[0]
		var do_block_string = block_strings[1]
		var to_block_string = block_strings[2]
		
		# search the block lists for these blocks
		ifBlock = ScriptData.get_block_by_name(ScriptData.IF_BLOCK_LIST, if_block_string)
		assert(ifBlock.type == Block.Type.IF, "Given if_block_string is not an IF block!")
		
		doBlock = ScriptData.get_block_by_name(ScriptData.DO_BLOCK_LIST, do_block_string)
		assert(doBlock.type == Block.Type.DO, "Given do_block_string is not a DO block!")
		
		toBlock = ScriptData.get_block_by_name(ScriptData.TO_BLOCK_LIST, to_block_string)
		assert(toBlock.type == Block.Type.TO, "Given to_block_string is not a TO block!")

	func try_execute(mon, friends, foes, animator):
		# check if this line should be executed
		var conditionIsMet = ifBlock.function.call(mon, friends, foes)
		if conditionIsMet:
			# get list of targets
			var targets = toBlock.function.call(mon, friends, foes)
			# perform the battle action
			await doBlock.function.call(mon, friends, foes, targets, animator)
                        mon.alert_turn_over()
		
		# return if this line was executed, so script knows not to 
		# attempt to execute other lines if this one took an action
		return conditionIsMet
	
	func as_string():
		return "%s %s %s" % [ifBlock.name, doBlock.name, toBlock.name]
```

Which also has an as_string function. We pass a string representing a line, such as 
```
IfAlways DoAttack ToRandomFoe
```
To the _init function of Line, and it will create the three blocks: If, Do, and To.

Execute is a bit trickier here. Basically, we check If the If-block's condition is met. If it is, we get the target of the action using the To-block. Then, we perform the action with the Do-block. 

```GDScript
class Block:
	enum Type{
		IF, DO, TO
	}
	
	var type
	var function
	var name
	
	func _init(blockType, blockName, blockFunction):
		self.type = blockType
		self.name = blockName
		self.function = blockFunction
```

The most important part of a block is that it has a (lambda) function associated to it. 

Here is an example of a Do-Block that perform a defend action:

```GDScript
# DO FUNCTIONS
# Perform a battle action 
#      self       friends      foes         animation helper      function should perform a battle action
# func(BattleMon, [BattleMon], [BattleMon], [Battle/Animator]) -> void

	Block.new(Block.Type.DO, "DoDefend", func(mon, friends, foes, target, animator):
		mon.perform_defend()
		),
```

The lambda function is this part:

```GDScript
func(mon, friends, foes, target, animator):
	mon.perform_defend()
```

A more complex attack block looks like this:
```GDScript
	Block.new(Block.Type.DO, "DoAttack", func(mon, friends, foes, target, animator):
		# play the animation and wait for it to finish
		animator.slash(target)
		await animator.animation_finished
		
		# then apply the actual damage from this attack
		mon.perform_attack(target)
		),
```

This also uses the passed in animator which simplifies handling of battle animations.

It's the same basic formula - BlockType, then the name of the block, then a lambda function performing whatever is necessary to do the action, in this case an attack.

For completion, here are some To-Blocks (which, unlike the Do-Block, returns something to be the target of the Do-Block):

```GDScript
	Block.new(Block.Type.IF, "IfAlways", func(mon, friends, foes): 
		return true
		)
```

And the most basic of If-Blocks, which just always returns true (remember, an If-Block is a conditional that determines if this line is run or not):

```GDScript
# TO FUNCTIONS
# Returns a list of targets
#      self       friends      foes            function should return targets
# func(BattleMon, [BattleMon], [BattleMon]) -> [BattleMon]

	Block.new(Block.Type.TO, "ToRandomFoe", 
	func(mon, friends, foes):
		return foes[Global.RNG.randi() % foes.size()]
		),
		
	Block.new(Block.Type.TO, "ToRandomFriend", 
	func(mon, friends, foes):
		return friends[Global.RNG.randi() % friends.size()]
		),
		
	Block.new(Block.Type.TO, "ToLowestHealthFoe", 
	func(mon, friends, foes):
		var lowestHealthFoe = null
		var lowestHealthFound = Global.INT_MAX
		for foe in foes:
			if foe.current_health < lowestHealthFound:
				lowestHealthFound = foe.current_health
				lowestHealthFoe = foe
		assert(lowestHealthFound > 0)
		assert(lowestHealthFoe != null)
		return lowestHealthFoe
		)
```
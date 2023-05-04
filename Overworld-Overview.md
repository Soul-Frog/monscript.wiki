Structure of the Overworld scene:

![image](https://user-images.githubusercontent.com/5073877/236101398-3807d188-790d-4882-be3a-84910ef31664.png)

![image](https://user-images.githubusercontent.com/5073877/236104962-bd3f5e7c-2986-4d56-bbb1-7a9fcf7e9b68.png)


The Overworld contains an Area.
An Area contains a set of Tiles, a Player, and any number of OverworldEncounters. StaticBody2D is an arbitrarily sized solid block I was testing; similar setups can be used to create, for example, impassible scenery objects like rocks and trees. An OverworldEncounter is a mon on the overworld which represents a team of mons in battle.

In the final game, when the player enters certain parts of the map, the game will transition to a new Area scene. For example, in Pokemon, when you enter a door (say, a Pokemon center), the game fades to black and a new scene (inside the Pokemon center) is loaded. Right now, MonScript has just one area, but this design should make it pretty easy to add more. New areas we add can be built in the Godot Editor visually, and share the same area.gd script. 

![image](https://user-images.githubusercontent.com/5073877/236102057-33ef1c0e-c9d8-4046-9447-2622d1188a00.png)

![image](https://user-images.githubusercontent.com/5073877/236102630-e36f1f01-da5e-4b19-b4c5-6c7d075e029b.png)

In the future, the Overworld.gd script will be responsible for handling transitions between Areas of the Overworld. Right now, it mostly just serves as a middleman, passing signals from Main down to Area (when handling battle results) and passing signals from Area back up to Main (for initiating a new battle).

Here is literally the entire script:

```GDScript
extends Node2D

signal battle_started

@onready var current_area = $Area

func _on_area_collided_with_encounter(overworld_encounter_mons):
	emit_signal("battle_started", overworld_encounter_mons)

func handle_battle_results(battle_end_condition):
	assert(battle_end_condition != Global.BattleEndCondition.NONE, "Battle end condition was not set.")
	
	current_area.handle_battle_results(battle_end_condition)
	
	print("TODO - HANDLE BATTLE LOSS")
```

### Area

So, next we can look at what the Area script does. It's pretty straightforward:

* When an OverworldEncounter node collides with the Player node, it emits a signal (which should start a battle). Area sees this signal, and emits a signal which Overworld then sees. Then Overworld emits a signal which Main sees, triggering Main to swap the scene to the Battle scene. (There's probably better ways to handle this signal propagation, which could be revisited in the future). Note that the signal here is emitted with parameters - an OverworldEncounter node is linked with a team of mons which the player needs to defeat in the battle. This list of mons is also propagated up to Main, where it is passed to BattleScene.setup_battle - this is how the data of "what mons are in this overworld encounter" gets to the battle scene. 

```GDScript
func _on_overworld_encounter_collided_with_player(overworld_encounter_collided_with):
	overworld_encounter_battling_with = overworld_encounter_collided_with
	emit_signal("collided_with_encounter", overworld_encounter_collided_with.mons)
```

* After a battle ends, if the player won, we need to remove the defeated OverworldEncounter from the map (otherwise we'll just immediately get into another battle with it, infinitely). In a similar chain of propagated calls, when a battle ends Main calls handle_battle_results in Overworld which calls handle_battle_results in Area. 

```GDScript
func handle_battle_results(battle_end_condition):
	assert(overworld_encounter_battling_with != null, "Must be battling against an overworld mon!")
	assert(battle_end_condition != Global.BattleEndCondition.NONE, "Battle end condition was not set.")
	if battle_end_condition == Global.BattleEndCondition.WIN:
		remove_child(overworld_encounter_battling_with)
	
	print("TODO - HANDLE ESCAPE FROM BATTLE")
```

As you can see, Area doesn't really do anything by itself, except wait for signals from OverworldEncounters. 

### Player

The Player node is extremely simple. It represents a Player on the Overworld, and does NOT contain data such as what the player's team of mons is or other game data (that data is stored globally in autoload singletons, which I'll discuss later). It's strictly a representation of the player character in the Overworld. 

![image](https://user-images.githubusercontent.com/5073877/236104417-ba0a0dca-40af-4d4c-93fd-4601c97e2ae6.png)

```GDScript
extends CharacterBody2D

@export var speed = 200

func _ready():
	assert(speed > 0)

func update_velocity(_delta):
	var input_direction = Input.get_vector("left", "right", "up", "down")
	velocity = speed * input_direction

func _physics_process(delta):
	update_velocity(delta)
	move_and_slide()

```

In the editor, certain collision layer/masks are set for the player: 

![image](https://user-images.githubusercontent.com/5073877/236104457-aa14b0fc-891c-4b84-aa26-e913f572b94b.png)

* 1 = player
* 2 = overworld encounter
* 3 = world terrain (for example, impassible/solid tiles)

Layer means "What am I?" So 1 is active here because the Player is, well, a Player.
Mask means "What do I collide with?" So 3 is active here because the Player should collide (and therefore be stopped by) overworld terrain. 

If we jump over to an OverworldEncounter node, you'll see the collisions are: 

![image](https://user-images.githubusercontent.com/5073877/236104650-ee11318c-e7cd-411a-a91e-0133178de69c.png)

So as expected, "What am I?" = an overworld encounter; "What do I collide with?" = world terrain.

### OverworldEncounters

OverworldEncounters is a bit more complex: 

![image](https://user-images.githubusercontent.com/5073877/236105035-a2aea89c-7fc0-4374-b0b6-388412ed3549.png)

An OverworldEncounter contains a...
* Sprite - which can later be easily swapped for an AnimatedSprite
* MovementTimer - right now, OverworldEncounters wander, stop for a certain period, then wander again, infinitely - the timer is used to track how long we have been moving or stopped - more advanced behaviors will be added later
* CollisionHitbox - which is used to determine collision with terrain
* BattleStartHitbox - which is smaller and used to determine collision with the player that starts a battle
* DebugTool - anoptional debugging utility that adds functions allowing the programmer to, among other things, draw lines and dots to the screen for debugging purposes. Here is the Overworld Encounter drawing its pathing raycasts to the screen:

![image](https://user-images.githubusercontent.com/5073877/236105278-6fbaa43e-3039-4ffd-af83-15f3d68e84e6.png)

Note the 'errors' on the CollisionHitbox and CollisionShape2D. OverworldEncounter is meant to be an 'abstract Node' - you should never be adding it to scenes directly. Instead, you should make a node which inherits from it, then update the Sprite, CollisionHitbox, and CollisionShape2D of this newly created node to be what you want. 

For example, the magnetfrog.tscn scene in overworld/mons inherits from OverworldEncounter: 
![image](https://user-images.githubusercontent.com/5073877/236105516-d381eb3d-9d48-4074-8fd1-2c60ae488eba.png)

It changes the Sprite, and adds these two hitbox shapes: 

![image](https://user-images.githubusercontent.com/5073877/236105546-b87def31-4ca9-4f61-a54f-43b3037eb535.png)
![image](https://user-images.githubusercontent.com/5073877/236105567-d19145af-d1fa-433a-b494-16ff73dfe125.png)
![image](https://user-images.githubusercontent.com/5073877/236105690-4717a943-a37e-464c-b68e-048ffb633aa7.png)

(OverworldEncounter has quite a lot of assertions to catch mistakes if you forget to add one of these when creating a new inherited scene, so nothing bad will happen if you forget - you'll just get a nice assertion reminder to fix that.)

Why am I doing it this way? Because this makes it easy to add new OverworldEncounters visually using the Godot editor - remember that different OverworldEncounters likely need different AnimatedSprites and hitboxes, which would be a big pain to set up entirely in code. This way, you just create a new inherited scene, then just update the sprite and collision shapes in the editor. Then you can drag the newly created scene directly into an Area you're building to place an encounter at a specific position. 

When you do create a new OverworldEncounter, there are a number of properties you can tweak: 

![image](https://user-images.githubusercontent.com/5073877/236105985-7f06a43b-ca56-471c-9fb0-c4b8c8d80e60.png)

To add things to the Inspector in the editor like this from code, use @export:

```GDScript
# the mons in this battle composition
@export_group("Mons")
@export var mon1Type = MonData.MonType.NONE
@export var mon1Level = 0
@export var mon2Type = MonData.MonType.NONE
@export var mon2Level = 0
@export var mon3Type = MonData.MonType.NONE
@export var mon3Level = 0
@export var mon4Type = MonData.MonType.NONE
@export var mon4Level = 0

@export_group("Overworld Movement")
# mon's speed while moving
@export var speed = 100
# how far the mon is allowed to wander when moving
@export var min_wander_range = 50
@export var max_wander_range = 150
# time the mon is stationary before attempting to move
@export var min_time_between_movement = 0
@export var max_time_between_movement = 0.2
```

You can set what mons will appear when you start a battle against this encounter entirely from the editor. In the future I'll add support for choosing what scripts they use in battle too. For now, you can set the species and level of the enemy team here. You can set some parameters on the movement of this OverworldEncounter, which also needs to be expanded upon in the future.

You can see the code which creates this battle team here in the constructor:

```GDScript
	# create mons for battle formation
	mons.append(MonData.createMon(mon1Type, mon1Level))
	if mon2Type != MonData.MonType.NONE:
		mons.append(MonData.createMon(mon2Type, mon2Level))
	if mon3Type != MonData.MonType.NONE:
		mons.append(MonData.createMon(mon3Type, mon3Level))	
	if mon4Type != MonData.MonType.NONE:
		mons.append(MonData.createMon(mon4Type, mon4Level))
	assert(not mons.is_empty(), "All mons are None!")
```

When the BattleStartHitbox collides with a player, it emits a signal which the OverworldEncounter is connected to; which causes OverworldEncounter to signal (to the connected Area) that a battle should be started. Note that OverworldEncounter passes itself as a parameter up to Area along with the signal:

```GDScript
func _on_battle_start_hitbox_body_entered(_body):
	emit_signal("collided_with_player", self)
```

Do you remember the discussion on collision layers/masks? Here is the setup for the BattleStartHitbox:

![image](https://user-images.githubusercontent.com/5073877/236106835-deefd0dd-3cd8-4c80-bb90-93159559a5c3.png)

It itself is nothing, but it looks for collisions with layer 1 - which is the player. 

Most of the rest of the class is dedicated to the random wandering behavior. At the start, we're idle:

```GDScript
func _start_idling():
	state = IDLE
	velocity = Vector2.ZERO
	movementTimer.wait_time = Global.RNG.randf_range(min_time_between_movement, max_time_between_movement)
	movementTimer.start()
```

When the timer goes off, we look for a place to move to:

```GDScript
func _randomize_wander_target():
	var success = false
	var attempts = 0
	while not success and attempts <= 1000: # try 1000 times to find a valid movement
		attempts += 1
		
		# choose a random nearby point
		# generate a value within the set [-max_wander, -min_wander]U(min_wander, max_wander) for both x and y
		var x_movement = Global.RNG.randi_range(min_wander_range, max_wander_range) * (1 if Global.RNG.randi_range(0, 1) else -1)
		var y_movement = Global.RNG.randi_range(min_wander_range, max_wander_range) * (1 if Global.RNG.randi_range(0, 1) else -1)
		var movement = Vector2(x_movement, y_movement)
		var trial_target = position + movement
		
		# create a raycast from each corner of the rectangle; if none collide, movement is safe
		var col_mask = 0b100 # 0b100 is a collision mask representing only the world collisions
		var x_offset = $CollisionHitbox.shape.size.x / 2.0
		var y_offset = $CollisionHitbox.shape.size.y / 2.0
		var top_left_offset = Vector2(-x_offset, -y_offset)
		var top_right_offset = Vector2(x_offset, -y_offset)
		var bottom_left_offset = Vector2(-x_offset, y_offset)
		var bottom_right_offset = Vector2(x_offset, y_offset)
		var line_start = position + top_left_offset
		var line_end = trial_target + top_left_offset
		var line_start2 = position + top_right_offset
		var line_end2 = trial_target + top_right_offset
		var line_start3 = position + bottom_right_offset
		var line_end3 = trial_target + bottom_right_offset
		var line_start4 = position + bottom_left_offset
		var line_end4 = trial_target + bottom_left_offset
		var query_topleft = PhysicsRayQueryParameters2D.create(line_start, line_end, col_mask)
		var query_topright = PhysicsRayQueryParameters2D.create(line_start2, line_end2, col_mask)
		var query_bottomleft = PhysicsRayQueryParameters2D.create(line_start3, line_end3, col_mask)
		var query_bottomright = PhysicsRayQueryParameters2D.create(line_start4, line_end4, col_mask)
		
		var result_topleft = get_world_2d().direct_space_state.intersect_ray(query_topleft)
		if result_topleft:
			continue
		
		var result_topright = get_world_2d().direct_space_state.intersect_ray(query_topright)
		if result_topright:
			continue
			
		var result_bottomleft = get_world_2d().direct_space_state.intersect_ray(query_bottomleft)
		if result_bottomleft:
			continue
			
		var result_bottomright = get_world_2d().direct_space_state.intersect_ray(query_bottomright)
		if result_bottomright:
			continue
		
		target = trial_target
		
		# get direction vector and set velocity
		var direction = (target - position).normalized()
		velocity = speed * direction
		state = MOVING
		
		success = true
		
		$DebugTool.clear_drawables()
		$DebugTool.add_line(line_start, line_end, Color.AZURE)
		$DebugTool.add_line(line_start2, line_end2, Color.BLUE_VIOLET)
		$DebugTool.add_line(line_start3, line_end3, Color.MAGENTA)
		$DebugTool.add_line(line_start4, line_end4, Color.GREEN)
		$DebugTool.add_point(target, Color.BLUE)

	assert(success, "Couldn't find a valid path - check your maximum and minimum wander range")
```

Ok holy shit that's a lot of code wow. It's not all very important though. Basically, from each corner of our collision rectangle, perform a raycast towr. If none of these raycasts collide with terrain, we know that this path is clear and can start moving. Try this 1000 times until we find a valid path. DebugTool draws these raycasts visually to the screen for debugging:

![image](https://user-images.githubusercontent.com/5073877/236107208-38ec5aa6-5d9f-4d8c-90bc-dee237bed3cf.png)
![image](https://user-images.githubusercontent.com/5073877/236107346-0d7959bc-2e83-4cd6-a226-3aa7112dc86a.png)

(The rectangle is the collision hitbox; the circle is the battle start hitbox)

Then after we reach the destination, we start idling again until the timer tells us it's time to move once more. 

And that's everything in the Overworld.
Lets start by looking at the node structure:

![image](https://user-images.githubusercontent.com/5073877/236717331-f67ad8b3-b49e-4e9d-ba29-b0c6672b82e3.png)

![image](https://user-images.githubusercontent.com/5073877/236717604-6f1f79d1-b3b3-4208-ad42-0697aaf35ced.png)

(I changed my Godot theme between writing the last part and this, sorry)

Timer is... a timer. Every time the timer goes off (I think it's set to 0.5 seconds right now, but needs to be tuned more), one 'battle tick' happens. 
The PlayerMons and ComputerMons nodes contain the player and computer BattleMons.
Note that the mons here are placeholders. Their positions are used when setting up the battle, but the mons visible in the editor are replaced by the actual mons in the battle during battle setup.
TileMap is used to construct the tiled background of the battle scene. In the future we might have multiple backgrounds.
Animator is a helper node that assists with battle animations.

### BattleMon

The mon nodes that each represent one mon in the battle are BattleMons.

![image](https://user-images.githubusercontent.com/5073877/236718448-c7d894a2-56e0-412d-af5f-2ba3e100c09e.png)

A BattleMon contains a Sprite, CollisionShape (which current does nothing but could, in the future, be useful), and currently two labels (one for AP and one for health, which will eventually be replaced by bars)

Different mons must each inherit from the BattleMon node. For example, to represent a magnetfrog in battle, we have to create a magnetfrog node which inherits from BattleMon. This is so the magnetfrog can have its own unique sprite and animations. 

The BattleMon script is somewhat complex, but the basic idea is that we first call init_mon to set up the BattleMon:

```GDScript
# Initializes this battle_mon with an underlying mon object
func init_mon(mon):
	base_mon = mon
	current_health = mon.get_max_health()
	max_health = mon.get_max_health()
	attack = mon.get_attack()
	defense = mon.get_defense()
	speed = mon.get_speed()
	_update_labels();
```

Update labels is a helper method that just updates the AP and health labels (this could probably be improved in the future).

Every time the Timer in the Battle scene goes off, battle_tick is called on the BattleMon:

```GDScript
func battle_tick():
	assert(base_mon != null, "Didn't add a mon with init_mon!")
	assert(attack != -1 and speed != -1 and defense != -1 and max_health != -1, "Stats were never initialized?")
	if not is_defeated():
		action_points += speed
		action_points = clamp(action_points, 0, ACTION_POINTS_PER_TURN)
		_update_labels();
		if action_points >= ACTION_POINTS_PER_TURN:
			emit_signal("ready_to_take_action", self) # signal that it's time for this mon to act
```

In battle_tick, the mon increments its AP and signals if the AP reaches max. 

After it signals, the battle scene will let the mon take an action with take_action:

```GDScript
# Take a single turn in battle
func take_action(friends, foes, animator):
	assert(friends.size() != 0, "No friends?")
	assert(foes.size() != 0, "No foes?")
	is_defending = false
	
	# tell our script to go ahead and execute an action
	base_mon.monscript.execute(self, friends, foes, animator)
```

Which has the mon use its MonScript object to take a turn.

The mon will be notified once the MonScript object is finished:

```GDScript
func alert_turn_over():
	assert(action_points == 100)
	action_points = 0
	_update_labels();
	emit_signal("action_completed")
```

So that the BattleMon itself can signal to the Battle node that its turn is over, so another mon may go. Only 1 mon can take action at the same time for animation reasons.

The other functions in BattleMon just allow the mon to perform different actions in battle, however these might be moved to the ScriptData global node at a later point;

```GDScript
# Perform this mon's special action 
func perform_special():
	assert(not is_defeated())
	@warning_ignore("integer_division")
	current_health += max_health / 10
	current_health = min(current_health, max_health)

# Perform an attack at the given target
func perform_attack(target):
	assert(not is_defeated())
	assert(not target.is_defeated())
	target.take_damage(attack)

# Called when this mon is attacked
# Damage taken is reduced by defense, then further divided by 2 if defending
func take_damage(raw_damage):
	var damage_taken = raw_damage - defense
	if is_defending:
		damage_taken /= 2
	current_health -= damage_taken
	current_health = max(current_health, 0);
	
	if current_health == 0:
		action_points = 0
		emit_signal("zero_health", self)
	
	_update_labels();

# A defend action reduces the damage taken by this mon by half until their next action
func perform_defend():
	assert(not is_defeated())
	is_defending = true

# Signal to battle.gd to try to escape the battle
func perform_run():
	assert(not is_defeated())
	emit_signal("try_to_escape")

# Pass, which skips the turn but keeps half of the action points
func perform_pass():
	assert(not is_defeated())
	action_points = 50
```

### Battle

To use the battle scene, setup_battle must be called: 

```GDScript
# Sets up a new battle scene
func setup_battle(player_team, computer_team):
	assert(state == EMPTY) # Make sure previous battle was cleaned up
	assert($PlayerMons.get_child_count() == 0, "Shouldn't have any mons at start of setup! (forgot to clear_battle()?)")
	assert($ComputerMons.get_child_count() == 0, "Shouldn't have any mons at start of setup! (forgot to clear_battle()?)")
	
	# add mons for the new battle
	for i in player_team.size():
		assert(i < PLAYER_MON_POSITIONS.size(), "Too many mons in player team!")
		_create_and_setup_mon(player_team[i], $PlayerMons, PLAYER_MON_POSITIONS[i])
	for i in computer_team.size():
		assert(i < COMPUTER_MON_POSITIONS.size(), "Too many mons in computer team!")
		_create_and_setup_mon(computer_team[i], $ComputerMons, COMPUTER_MON_POSITIONS[i])
	action_queue.clear()
	is_a_mon_taking_action = false
	
	assert($PlayerMons.get_child_count() != 0, "No player mons!")
	assert($ComputerMons.get_child_count() != 0, "No computer mons!")
	assert(action_queue.size() == 0)
	assert(not is_a_mon_taking_action)
	state = BATTLING

# Helper function which creates and connects signals for BattleMon
func _create_and_setup_mon(base_mon, teamNode, pos):
	var new_mon = load(base_mon.get_battle_scene()).instantiate()
	new_mon.init_mon(base_mon)
	teamNode.add_child(new_mon)
	new_mon.ready_to_take_action.connect(self._on_mon_ready_to_take_action)
	new_mon.try_to_escape.connect(self._on_mon_try_to_escape)
	new_mon.zero_health.connect(self._on_mon_zero_health)
	new_mon.action_completed.connect(self._on_mon_action_completed)
	new_mon.position = pos
```

That looks like a lot. But basically, it just creates the mons passed in as the player_team and computer_team as BattleMons and 
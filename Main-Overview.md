The entry point for the program is main.tscn.

Main has a list of scenes in a child node called Scene. Right now, there is an Overworld scene and Battle scene in this list. Main is also in charge of the Debug Console, since it appears and is active in both the Overworld and Battle scenes.

![image](https://user-images.githubusercontent.com/5073877/236099529-ac7d5f56-ff36-41df-be88-90b9157fd77a.png)


Only one scene is active at a time. Main removes the other scene from the 'scene tree', which means it does not receive any updates or draw to the screen, and stores it in a variable so it can be added back to the scene tree at a later time. 

You can see Main remove the battle scene from the scene tree here at the start of program execution:
```GDScript
func _ready():
	$Scenes.remove_child(battle_scene)
	state = State.OVERWORLD
```

Main is in charge is switching the active scene and, later, handling transitions between scenes. 

The Overworld scene may, at any time, signal that a battle has started. Main receives this signal and performs the necessary setup and scene switching to move to the battle scene: 

```GDScript
func _on_battle_started(computer_encounter_team):
	state = State.BATTLE
	battle_scene.setup_battle(PlayerData.team, computer_encounter_team);
	
	# switch to battle scene
	$Scenes.call_deferred("remove_child", overworld_scene)
	$Scenes.call_deferred("add_child", battle_scene)
```

And after the battle ends, the Battle scene will signal that the battle ended. Main receives this signal, does some cleanup, and switches back to the Overworld scene: 

```GDScript
func _on_battle_ended(battle_result):
	assert(battle_result.end_condition != Global.BattleEndCondition.NONE, "End condition was not set before battle ended.")
	assert(state == State.BATTLE)
	state = State.OVERWORLD
	
	# delete overworld encounter if win; respawn player if lose; handle running
	overworld_scene.handle_battle_results(battle_result.end_condition)
	
	# give experience to player's mons who participated in battle
	for mon in PlayerData.team: 
		mon.gain_XP(battle_result.xp_earned)
	
	# clean up the battle scene
	battle_scene.clear_battle();
	
	# switch back to overworld scene
	$Scenes.call_deferred("remove_child", battle_scene)
	$Scenes.call_deferred("add_child", overworld_scene)
```
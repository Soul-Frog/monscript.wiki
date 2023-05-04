The entry point for the program is main.tscn.

Main has a list of scenes in a child node called Scene. Right now, there is an Overworld scene and Battle scene in this list. Only one scene is active at a time. Main removes the other scene from the 'scene tree', which means it does not receive any updates or draw to the screen, and stores it in a variable so it can be added back to the scene tree at a later time. 

`
func _ready():
	$Scenes.remove_child(battle_scene)
	state = State.OVERWORLD
`

Main is in charge is switching the active scene and, later, handling transitions between scenes. 


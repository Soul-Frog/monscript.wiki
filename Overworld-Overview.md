Structure of the Overworld scene:

![image](https://user-images.githubusercontent.com/5073877/236101398-3807d188-790d-4882-be3a-84910ef31664.png)

As you can see, the Overworld contains an Area node. In the final game, when the player enters certain areas of the map, the game will transition to a new Area scene. For example, in Pokemon, when you enter a door (say, a Pokemon center), the game fades to black and a new scene (inside the Pokemon center) is loaded. Right now, MonScript has just one area, but this design should make it pretty easy to add more. New areas we add can be built in the Godot Editor visually, and share the same area.gd script. 

![image](https://user-images.githubusercontent.com/5073877/236102057-33ef1c0e-c9d8-4046-9447-2622d1188a00.png)

![image](https://user-images.githubusercontent.com/5073877/236102630-e36f1f01-da5e-4b19-b4c5-6c7d075e029b.png)


In the future, the Overworld.gd script will be responsible for handling transitions between Areas of the Overworld. Right now, it mostly just serves as a middleman, passing signals from Main down to Area (when handling battle results) and passing signals from Area back up to Main (for initiating a new battle).

![image](https://user-images.githubusercontent.com/5073877/236102406-f2f1d370-af5f-4e63-bda4-13affeff4146.png)




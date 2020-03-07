# About Warcraft 2 UI
The Warcraft 2 UI is made out of simple squares outside the game window so that it doesn't interfere with the view and doesn't distract the player. The only elements that overlap to the game are the selection boxes and the mouse.

[[https://github.com/BleachKrieg/Proyecto-II/blob/master/Wiki/images/In-GameScreenOriginal.png]]

In the left bar we can find the pause and menu buttons, the minimap, the selected entities, their information and the buttons for the possible actions. On the top bar we find the different resources that the player owns.

### Change:
After seeing this UI we thought it was a little ugly and did not have a good usability, so we thought about using the UI from Warcraft 3 and adapt it.

# Warcarft 3 UI
The Warcraft 3 UI is much better than the old one, it has an artistic design so it's prettier and it has better usability and accessibility.

[[https://github.com/BleachKrieg/Proyecto-II/blob/master/Wiki/images/Warcraft3UIOriginal.jpg]]

This game has a big modders community that makes content to customize the game as you like. We wanted a UI at least similar to the Warcraft 2 UI so we searched in this modders community for a UI design inspired or similar to the one in Warcraft 2.
We found this UI:

[[https://github.com/BleachKrieg/Proyecto-II/blob/master/Wiki/images/UI_Complete.png]]

# Our UI Implementation
We adapted the contents of the Warcraft 2 UI to the warcraft 3 UI in this way (this is a scheme of where every element goes):

[[https://github.com/BleachKrieg/Proyecto-II/blob/master/Wiki/images/UI_Layout_Sketch.png]]

## Menus flow diagram
[[https://github.com/BleachKrieg/Proyecto-II/blob/master/Wiki/images/UI%20General%20FlowChart.png]]
## Main menu
It has five options: Continue, new game, options, credits and exit.
[[https://github.com/BleachKrieg/Proyecto-II/blob/master/Wiki/images/MainMenuScreen.png]]
## Options menu
_The options are susceptible to change. This is an example of what the options could be._
It has diferents options: Music volume, Fx volume, v-sync and fullscreen.
//Image//
## Credits menu
It has one button: back.
[[https://github.com/BleachKrieg/Proyecto-II/blob/master/Wiki/images/CreditsScreen.png]]
## Pause menu
It has three button: resume, options and exit.
//Image//
## In-game UI
[[https://github.com/BleachKrieg/Proyecto-II/blob/master/Wiki/images/In-GameStatsOriginal.jpg]]

### Details of the In-game UI
All the icons are from the original Warcraft 2, the main in-game UI is from Warcraft 3 and the main and pause menus have to be extracted from the Warcraft 2 game.

In the down-left corner we find the minimap, that has a [fog of war effect](https://nerdburglars.net/what-is-fog-of-war/) and shows the troops and the buildings locations.

//Image//

Next to the minimap there is the image of the selected troop with his life.

//Image//

After the image there is a panel where all the selected troops are displayed and when you click one of them, the information about the selected troop will show up.

//Image//

Next to it there's a small inventory panel.

//Image//

To the right of the whole there is another panel that shows all the habilities and actions you can perform with the troops.

//Image//

In the top bar there is a pause button and all the resources that the player owns.

//Image//

# Guidelines for the UI
We decided to follow the guidelines of the original Warcraft 2, but improving a little bit in the art. By following the Warcraft 2 guidelines i mean that the main texture is stone and the icons will be ripped from the original game.

We spent some days searching for the menu's font and didn't find it. We agreed to use a different font but similar and found this one:

[[https://github.com/BleachKrieg/Proyecto-II/blob/master/Wiki/images/FontImage.PNG]]

[Alagard Font](https://www.dafont.com/es/alagard.font?text=Continue+game&back=bitmap) made by Hewett Tsoi.
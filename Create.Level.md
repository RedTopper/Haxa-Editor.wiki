# Creation -> Your First Level

Creating levels in SuperHaxagon is easy. From scratch, the order of operations looks like this.

1. [Download Java](https://java.com/en/download/) if you do not already have it
1. [Grab the latest release](https://github.com/RedInquisitive/Haxa-Editor/releases)
1. Launch the jar file in a location that can create files. This will create your "Project Folder"
1. Press "Create new level" and give it a name. You'll  be able  to rename it later. 
 1. note: levels are ordered by file name on the main menu. 
1. Hurray! You can now start editing the fields as described below

|   Type   | Thing      | Description |
|----------|------------|-------------|
| `String` | Name       | The name of the level. This is can be different then the file name, and will be displayed on the title screen|
| `String` | Difficulty | The "difficulty" of the level. Can be  any string. |
| `String` | Mode       | The mode of the level. Can be any string.          |
| `String` | Creator    | The creator of the level. Usually your username.   |
| `String` | Music File | The music file you would like to load from the SDMC|
| `float`  | Wall Speed | The speed the  walls  move towards the player in pixels per frame |
| `float`  | Rotation step | The  speed which the level will rotate. This number is usually `TAU` (aka 2.0 * Math.PI) `/ somenumber`, where `somenumber` is the step per frame. <br>Example: if `somenumber` is 30, it will take 30 frames to rotate the hexagon (very fast!) |
| `float`  | Human step | Similar to Rotation step, this defines how fast the cursor  should move when pressing a button. |
| `int`    | Pulse speed | How fast, in frames, the level should take  to cycle to the next  color <br> Example: you have two colors  and a pulse speed  of  60. The level will flash between each color every second |
| `int`    | LevelIndex  | The index of the level that will be executed next after 90 seconds |

Note  about colors: You can have as many colors as  you want in any column, they do not have to contain the same amount. Each group of  colors  will cycle  independently.

| Colors | Description  |
|--------|--------------|
|   Background Primary  | One  of the background colors of the level. |
|   Background Secondary| The other background colors of the level.   |
|   Foreground          | The color of both walls and the hexagon rim |

Note about patterns: The "Available patterns" is automatically populated by  the same list for any  level   you create. This allows you to reuse patterns in different levels.
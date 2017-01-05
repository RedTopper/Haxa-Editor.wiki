# Creation -> Your First Walls

You've gotten this far, the last step in level creation is to position your walls. Here is the information you need to do so:

1. Press "Add Wall" if you have not done so already
1. Select the wall from the  list (should be already selected)
1. Use the information below  to  edit the wall

UPDATE THE GRAPHIC ON THE  RIGHT BY PRESSING TAB AFTER A CHANGE  IS MADE!

| Type | Name | Description |
|------|------|-------------|
|`int` | Wall Distance | The distance the wall will appear from  the center. While this number can be negative, it might make it impossible to transition between patterns. Higher numbers will make the wall appear farther away. |
|`int` | Wall Height   | The height of the wall starting from the distance to  the distance plus the height in pixels.  16 is the default height, but you can make it anywhere >= 8 |
|`int` | Wall Side     | The side the wall will appear on, starting at 0 to less than the value of pattern shape. |

You should be able to  see the walls update on  the right hand of the screen. It's usually best you just tinker with the pattern editor at this point to get a feel of what the values do.
# Welcome to the REQUIREMENT-1 wiki!

## Requirements:
1. Three types of invaders
2. Invader Movement
3. Random firing
4. Speed increases as invaders die
5. Testing

### There are three types of invaders:
I created a list called rows_setup, which includes the three types of invaders and their point values:
The spawn_invaders() function goes through this list and creates rows of invaders, filling a single invaders array.
This ensures that all three alien species are represented in the game as indicated.

### Invader Movement:
The invaders move side to side, depending on the move_right direction flag.
Their position is recalculated for each frame, according to this flag.
A boundary check is done on test_x; any invader crossing the boundary of the screen causes the entire formation to turn direction and move down a row.

### Random firing:
Using pygame.time.get_ticks(), a timer can be used to keep track of elapsed time.
After a while, an invader randomly chosen from invaders fires.
An invader spawns a bullet immediately under itself and adds the invader bullet to the list of invader bullets.
This provides the random behavior in the invaders' firing.

### Speed increases while the invaders become dead:
As they are destroyed, their invader speed increases automatically.
This is done by keeping track of the number of invaders at the beginning and subtracting the number of invaders remaining at any point.
Speed formula: enemy_speed = 0.3 + dead * 0.07

## Conclusion:
Three kinds of invaders ✅
Invader Movement ✅
Random firing ✅
Death of invaders increases speed ✅
Testing ✅

Requirement-1 is successful!!
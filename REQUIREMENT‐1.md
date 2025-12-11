# Welcome to the REQUIREMENT-1 wiki!

## Requirements:
1. Three types of invaders
2. Invader Movement
3. Random firing
4. Speed increases as invaders die
5. Testing

### Three types of invaders: 
* I created a list named rows_setup which defines the three types of invaders by assigning each alien sprite and score value. 
* The spawn_invaders() function loops through this structure and generates rows of invaders, adding them into a single invaders array. 
* This ensures all three alien types appear in the game as required.

<img width="751" height="913" alt="image" src="https://github.com/user-attachments/assets/a19d5273-e4a8-4b27-b719-cf9ffe24b975" />

### Invader Movement:
* The invaders move horizontally using a direction flag (move_right). 
* Their position is updated every frame based on this direction. 
* A boundary check is performed using test_x, and if any invader reaches the screen edge, the entire formation reverses direction and moves downward. 

https://github.com/user-attachments/assets/0b1e466d-568a-4e7e-a162-399b219797f5

### Random firing:
* A timer is implemented using pygame.time.get_ticks(). 
* When enough time has passed, one invader is randomly chosen using random.choice(invaders). 
* A bullet is then created beneath that invader and added to the invader bullet list. 
* This achieves the required random enemy firing mechanic.

https://github.com/user-attachments/assets/02c678b6-9c45-40d2-8bcb-4b1d59466694

### Speed increases as invaders die:
* The speed increases automatically as invaders are destroyed. 
* This is achieved by keeping track of the total invaders at the start and calculating how many have been removed. 
* The speed formula: ( enemy_speed = 0.3 + dead * 0.07 )

### Testing:
To test Requirement 1, a Defender class was implemented with the ability to shoot bullets. Bullet collision detection was added between the player’s bullets and the invaders to verify correct interaction. When a bullet collides with an invader, the invader is removed from the invaders array, which confirms that the movement system, collision logic, and invader reduction behavior function as expected.


https://github.com/user-attachments/assets/c543dd9e-e0e4-4ab9-944c-14bd8cccbeaf

### Conclusion:
1. Three types of invaders ✅
2. Invader Movement ✅
3. Random firing ✅
4. Speed increases as invaders die ✅
5. Testing ✅

Requirement-1 is successful!!
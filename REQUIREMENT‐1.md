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

### Random firing
* A timer is implemented using pygame.time.get_ticks(). 
* When enough time has passed, one invader is randomly chosen using random.choice(invaders). 
* A bullet is then created beneath that invader and added to the invader bullet list. 
* This achieves the required random enemy firing mechanic.

https://github.com/user-attachments/assets/02c678b6-9c45-40d2-8bcb-4b1d59466694


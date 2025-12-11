# Welcome to the REQUIREMENT-3 wiki!

## Requirements:
1. Four Green Barriers
2. Collision With Barriers
3. Testing

### Four Green Barriers:
* I created four green defensive barriers that sit between the player and the invaders.
* Each barrier is built using a barrier mask, which shapes it into the classic Space-Invaders style.
* The mask is read row-by-row, and wherever the value is 1, a small block is created. These blocks together form the full shield.

<img width="749" height="917" alt="image" src="https://github.com/user-attachments/assets/a77355e3-44c1-4cf0-a9fb-dd3d09ad103f" />

### ## Collision With Barriers:
* I added collision detection so that every bullet, whether fired by the player or an invader, interacts with the barrier blocks.
* When a bullet hits a barrier block, that block is removed, making the shield gradually disappear.
* Player bullets and invader bullets both damage the barrier.
* This creates a realistic system where the shield slowly breaks down depending on the direction of attacks.

### Testing:
* For testing, I temporarily added an invader, a defender, and both invader bullets and defender bullets.
* This allowed me to verify that the barriers correctly detect collisions from both sides and that the barrier blocks disappear when hit.

https://github.com/user-attachments/assets/7b2596f0-8559-4e25-9042-bd752810b921

### Conclusion:
1. Four Green Barriers ✅
2. Collision With Barriers ✅
3. Testing ✅

Requirement-2 is successful!!
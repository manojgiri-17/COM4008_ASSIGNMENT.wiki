# Welcome to the REQUIREMENT-2 wiki!

## Requirements:
1. Defender (Player)
2. Defender Movement
3. Defender Bullet and Collision
4. Life Bars
5. Testing

### Defender (Player):
* The defender is created using a Defender class. 
* This class stores the player’s position, speed, lives, and hitbox using a rectangle. Using a class keeps all player-related logic organized and easy to manage. 
* The defender is positioned at the bottom of the screen.

<img width="750" height="910" alt="Screenshot 2025-12-11 023225" src="https://github.com/user-attachments/assets/70034875-6b28-4ab1-8b81-c9d2162f9cb5" />


### Defender Movement:
* The defender can move left and right using the keyboard arrow keys. 
* Continuous movement is handled using pygame.key.get_pressed(), which allows smooth motion while a key is held. 
* Boundary checks prevent the player from moving outside the screen.

https://github.com/user-attachments/assets/be06851e-b017-46ea-b14d-0ded227fe348

### Defender Bullet and Collision:
* The player can shoot multiple bullets continuously by pressing the space bar. 
* Each bullet is added to a list and moves upward. 
* Collision detection uses pygame.Rect.colliderect() to check if a bullet hits an invader. 
* When a collision occurs, the bullet and the invader are both removed.

https://github.com/user-attachments/assets/6f9696d0-f3ef-4fac-8d12-93accda0df4f

### Life Bars:
* The defender starts with three lives. 
* When hit by an enemy bullet, one life is lost and the player respawns. 
* The remaining lives are displayed on the screen using small life icons, giving clear visual feedback to the player.

<img width="751" height="916" alt="Screenshot 2025-12-11 023805" src="https://github.com/user-attachments/assets/f9541d12-4d93-4534-b4b4-529ac6f5005c" />

### Testing:
For testing purposes, an Invader class was temporarily added so that invaders could shoot randomly. This allowed me to test player collision, life loss, and respawn behavior.

https://github.com/user-attachments/assets/fcaf3435-f99a-49a0-ba61-74bfdbb8aa9a

### Conclusion:
1. Defender (Player) ✅
2. Defender Movement ✅
3. Defender Bullet and Collision ✅
4. Life Bars ✅
5. Testing ✅

Requirement-2 is successful!!

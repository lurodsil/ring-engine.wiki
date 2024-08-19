In Ring Engine, we have several types of cameras, each with a simple yet robust working mode. Cameras were one of the most challenging things to get working well, so if you change something, please know what you're doing (better not to mess with it). Here are some of the available camera types:

# Main Camera
This is the primary camera used for free movement, allowing you to rotate the view using the mouse or analog sticks. Settings can be adjusted as needed, and they are self-explanatory.

![image](https://github.com/user-attachments/assets/34acc5da-0df4-4eed-8a3b-58e7f9eeff3d)
![Free](https://github.com/user-attachments/assets/bc26a0e0-255d-4eab-add7-e2adcd093f04)

# Change Volume Camera
Activate a different type of camera when the player is inside the trigger. The camera with the highest value will have the lowest priority, which is useful when you need one trigger inside another.

![image](https://github.com/user-attachments/assets/c59ed49e-654b-4c13-b369-0547aba19ab5)

# Obj Camera Parallel
Follows the player looking to one direction only, used in 2D sections or even 3D, the most common camera. (boost distances are not working yet).

![image](https://github.com/user-attachments/assets/a039c8c3-bc16-4b0a-ab0a-89be51955d02)

# Obj Camera Pan
The camera will be fixed at a point and will focus on the player. Leave "Move to Position" unchecked if you want to cut directly to this camera instead of interpolating to its position.

![image](https://github.com/user-attachments/assets/cbbaa313-a011-4a70-b4c2-0a94ab67be1f)

# Obj Camera Vertical
Commonly used on the goal ring.

![image](https://github.com/user-attachments/assets/515495f6-293c-4a27-8786-ab35e4dfb752)
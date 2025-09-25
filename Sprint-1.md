Welcome to the Player1 wiki!
Sprint 1

# Aim: To create a responsive character controller

My goal is to design a character that feels incredible to control. To do that I’m starting completely from scratch and building the controller from the ground up. I’m drawing inspiration from games like Celeste, Hollow Knight, and Metroid Dread, all of which have famously tight, precise movement.

I want instant responsiveness—no input lag, no floaty jumping, no sliding after the arrow key is released. The player should feel fully in control at every moment, with minimal start-and-stop delay.

For now I’m using a simple placeholder character that I’m animating myself. This lets me focus on mechanics first and refine visuals later. My target is to finish the core controller mechanics by week 9, and to have at least a rough design of the final character sketched out.

I’m experimenting with how many frames each action needs, making sure key poses stand out and adding follow-through with secondary motions. The design will stay basic because there’s a lot of animation work ahead:

Idle

Move

Jump / Fall

Attack (straight, up, down)

Glide

Knocked

Dash

This sprint is all about locking in that responsive “feel” before worrying about polish.

<img width="360" height="360" alt="BillyIdle_00004" src="https://github.com/user-attachments/assets/e728aa77-9316-45d9-9b55-59a0e29d6601" />

Every game I am taking inspiration from uses tight controls with very fine tuning. I have created the player script to be easily adjustable within the inspector. For example the  Move, Jump, Double Jump, buffers, Glide, gravity can be changed in realtime to test movements and speeds. This is the start of the player script and I will be adding a lot more in future sprints. 
<img width="649" height="955" alt="PlayerInspector" src="https://github.com/user-attachments/assets/af2c54fb-3854-445e-83c3-4c7fa0db1e73" />

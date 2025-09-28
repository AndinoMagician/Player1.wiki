## Welcome to the Player 1 Wiki!
## Sprint 1

# Aim: Create a responsive character controller

My goal is to design a character that feels amazing to control. To achieve that, I’m starting completely from scratch and building the controller from the ground up. I’m drawing inspiration from games like Celeste, Hollow Knight, and Metroid Dread, all famous for their tight, precise movement.

I want instant responsiveness: no input lag, no floaty jumping, no sliding after the arrow key is released. The player should feel in control every moment, with minimal start and stop delay.

For now I’m using a simple placeholder character that I’m animating myself. This lets me focus on mechanics first and refine visuals later. My target is to finish the core controller mechanics by Week 9 and have at least a rough design of the final character sketched out.

I’m experimenting with how many frames each action needs, making sure key poses stand out and adding follow through with secondary motions. The animations will stay basic for now because there’s still a lot of work ahead:

Idle

Move

Jump / Fall

Attack (straight, up, down)

Glide

Knockback

Dash 

This sprint is all about locking in that responsive feel before worrying about polish.

<img width="360" height="360" alt="BillyIdle_00004" src="https://github.com/user-attachments/assets/e728aa77-9316-45d9-9b55-59a0e29d6601" />

Every game I’m referencing uses extremely fine-tuned controls. I’ve created the player script to be highly adjustable in the Inspector: move speed, jump height, double jump, buffers, glide speed, and gravity can all be tweaked in real time to test different settings.

To help the game feel responsive, I’ve added mechanics like jump buffering and coyote time, just like Celeste and Hollow Knight. Jump buffering allows the player to press jump a few frames before landing and still perform the action, so inputs always feel responsive. Coyote time gives the player a brief window to jump after leaving a ledge. Both systems help avoid the frustrating “I pressed the button but nothing happened” moment that feels like input lag.

# Button-layout issues

One challenge I’m still working through is the control scheme. I usually play with a controller, not keyboard and mouse, and I plan to add controller support in a later sprint.
On keyboard, though, I currently have:

Space – Jump / Double Jump

K – Attack

J – Glide

L – Dash (to be implemented in Sprint 2)

This will probably change every week until it feels natural. The main sticking point is the glide. Ideally it would share the same button as the jump. Jump then while in the air hold to glide, but double jump makes that tricky. Right now it feels clunky to jump, double jump, and then press a different key to glide. I might remove the double jump or find a smarter input method.

I keep thinking about games where the controls never quite feel intuitive. Metroid Dread is a good example: it sometimes asks for too many simultaneous inputs during boss fights. My goal is for the controls to disappear so the player feels like the game is an extension of themselves, reacting without conscious thought.

## Next sprint

Sprint 2 will focus on adding the dash, implementing all attack variations, and creating the animations to match.

Here’s how my Inspector looks after Sprint 1:

<img width="649" height="955" alt="PlayerInspector" src="https://github.com/user-attachments/assets/af2c54fb-3854-445e-83c3-4c7fa0db1e73" />

# Reflection

This sprint felt like a solid start toward a truly responsive character controller. I now have the core inputs and basic movement working well enough to demo in class, even though only a handful of the character’s animations are complete.

The character itself comes from my personal project, so I’m re-using some of those animations here. Because the mechanics in this game differ, I’ll need to create a few new, project specific animations as development continues.

After presenting my progress, the feedback was encouraging: keep pushing in this direction and continue refining the feel of the controls. I was also advised to study games like Skullgirls for animation principles tailored to games, a reminder that solid animation fundamentals can make gameplay feel even more responsive.

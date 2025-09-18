Welcome to the Player1 wiki!

Aim: To create a responsive character controller. 

Sprint 1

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

Sprint 2

Animator Layers
Getting the animations to blend correctly turned out trickier than expected. I need three attack types—standard, upward, and downward—but when I first wired them in, each attack state transitioned from Any State directly to the attack. The problem: if I jumped and pressed the attack button, the attack played for a single frame before reverting to the Jump/Fall animation.

After a lot of trial and error (and some frantic Googling), I discovered that creating a new animation layer and adjusting its weight allows the attack animation to override the base layer. Now, when I attack mid-air, the attack plays fully before returning to the Jump/Fall state. Exactly the behavior I wanted.

Adding a Dash
I also introduced a short, snappy dash move. At first the player’s regular movement code overrode the dash logic, so the burst never triggered correctly. The fix was simple: add a !isDashing check to the movement function. With that in place it worked perfectly.

Rather than just sliding the player quickly across the screen, I wanted a sense of momentum—multiple trailing frames that “catch up” to the character. I built a custom animation using a sprite sheet with several overlapping poses, which gives the dash a cool drag-behind effect and makes it feel powerful and stylish.
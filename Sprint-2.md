Sprint 2
# Attacks

Implementing the code for the attacks was pretty straight forward. I simply have the button input for the attack then added if pressing W it would perform a up attack. If pressing S and is not grounded it would perform the down attack. The buttons all work correctly I have not set up any hit boxes yet, I am just trying to get it to run correctly first. 
<img width="767" height="407" alt="AttackCode" src="https://github.com/user-attachments/assets/24917c82-023c-4ebb-bcc0-b6513a9daee2" />

Getting the animations to blend correctly turned out trickier than expected. I need three attack types: standard, upward, and downward, but when I first wired them in, each attack state transitioned from Any State directly to the attack. The problem: if I jumped and pressed the attack button, the attack played for a single frame before reverting to the Jump/Fall animation.

![AnimatorPlayer1](https://github.com/user-attachments/assets/3dad8935-ab5b-4173-bbcf-34f201a4c704)


After a lot of trial and error (and some frantic Googling), I discovered that creating a new animation layer and adjusting its weight allows the attack animation to override the base layer. Now, when I attack mid-air, the attack plays fully before returning to the Jump/Fall state. Exactly the behavior I wanted.



# Adding a Dash

I also introduced a short, snappy dash move. At first the player’s regular movement code overrode the dash logic, so the burst never triggered correctly. The fix was simple: add a !isDashing check to the movement function. With that in place it worked perfectly.

Rather than just bursting the player quickly across the screen, I wanted a sense of momentum with multiple trailing frames that “catch up” to the character. I created a custom animation using a sprite sheet with several overlapping poses, which gives the dash a cool drag-behind effect and makes it feel powerful and stylish.
<img width="620" height="540" alt="BillyDashSmall" src="https://github.com/user-attachments/assets/77d2c3e4-5523-44c3-a6f6-1b26a7f3ba6d" />









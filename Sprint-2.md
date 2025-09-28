Sprint 2

# Attacks

Implementing the attack code was pretty straightforward. I mapped a basic attack to a single button, then added conditional checks:
If the player is holding W, the character performs an upward attack.
If the player is holding S and not grounded, a downward attack plays.
The inputs all work correctly, though I haven’t set up hitboxes yet, I’m focused on getting the logic running first.

<img width="767" height="407" alt="AttackCode" src="https://github.com/user-attachments/assets/24917c82-023c-4ebb-bcc0-b6513a9daee2" />

The bigger challenge was animation blending. I need three attack types: standard, upward, downward, but at first each was wired to transition from Any State directly to its clip. That worked on the ground, but in mid air the attack animation would flash for a single frame before the controller snapped back to Jump/Fall. It looked like glitchy.

After plenty of trial, error, and a bit of late night Googling, I discovered the fix: a separate animation layer with its own weight. This lets the combat layer temporarily override the base layer, so an aerial crunch now plays in full and only returns to Jump/Fall once the attack finishes.
That tiny change completely transformed the attacks and I finally have the satisfying responsiveness I wanted.

![AnimatorPlayer1](https://github.com/user-attachments/assets/3dad8935-ab5b-4173-bbcf-34f201a4c704)

# Animations

I’ve been revisiting Module 7 and rewatched that Skullgirls GDC talk to refine my animation philosophy. One key lesson is anticipation, the little wind up before an action. In general animation from Disney, you can afford to add as much anticipation as needed, the animations can be a little more loose and flowy, but in games it’s a balancing act: too much anticipation makes controls feel sluggish, too little and the action loses weight.

For my jump animation I’m aiming for clarity and snap:

Total length: 12 frames.

Key pose: Hit in 3 frames with a subtle wind art overlaid to give a upward impression.

Peak hold: 4 frames to give players a clear moment of lift.

Fall prep: 5 frames easing into the descent.

Because the clip doesn’t loop, it naturally hangs on the final pose until the Fall state takes over.
To keep it lively I added faint motion blur on fast moving limbs, a tiny detail, but it helps sell the speed and gives the sprite a bit of personality.

Note: Order of sprite sheet: Top Row 1, 2, 3, 10  Middle Row 4, 5, 6, 11  Bottom Row 7, 8, 9, 12

<img width="720" height="540" alt="BillyJump copy" src="https://github.com/user-attachments/assets/54611da7-71a7-4252-9fd8-dfc88868ad25" />

In the Skullgirls GDC talk, Mariel Cartwright explains the value of limited frame counts per animation. For example, a light attack might use only 5–6 frames: the first for anticipation, then the key pose, followed by the follow through and a return to idle.

I’ve applied that thinking to my Up Attack, narrowing it down to just four frames. To fine tune pacing, I can also adjust the sample rate for each clip within Unity. For instance, my jump animation is set to 24 samples per second, but the first three frames, the anticipation, play very quickly. After that, I space the remaining frames to 12 samples per second so the motion eases into the final fall sprite.

Because Unity renders animations at the game’s full frame rate, players can’t really see whether a clip is sampled at 12 or 24 fps. Most of my animations run at 12 samples per second, which gives enough visual clarity without bloating the sprite count or wasting memory.

The Up Attack can be triggered on the ground by holding Up/W and pressing the attack button, or performed mid-air with the same input. That meant I had to design the animation carefully so the body returns to a neutral pose at the end. From there it can cleanly transition either to the ground’s idle state or to the fall animation if executed in mid-air.

<img width="928" height="180" alt="BarryUpAttack" src="https://github.com/user-attachments/assets/3db5fbaf-f5dc-4a6b-b446-e6208cde759a" />

# Knockback

I’ve created basic trap and enemy scripts (literally just placeholders) to start testing the player’s attacks and damage interactions.
For the game to feel responsive, the player needs to experience a clear knockback whenever they collide with a trap or enemy.

Inside the Inspector I can easily tweak both the force and direction of that knockback, as well as the duration it lasts. Right now the knockback animation is a simple six frame clip that does the job for early testing.

Next, I plan to layer in screen shake and sound effects to sell the impact. Small touches like camera shake and audio feedback go a long way toward making the hit feel powerful and the controls more satisfying.
Even though it’s just early polish, these details will help the player experience feel tighter and more enjoyable overall.

# Adding a Dash

I also introduced a short, snappy dash move. At first the player’s regular movement code overrode the dash logic, so the burst never triggered correctly. The fix was simple: add a !isDashing check to the movement function. With that in place it worked perfectly.

Rather than just bursting the player quickly across the screen, I wanted a sense of momentum with multiple trailing frames that “catch up” to the character. I created a custom animation using a sprite sheet with several overlapping poses, which gives the dash a cool drag behind effect and makes it feel powerful and stylish.

<img width="620" height="540" alt="BillyDashSmall" src="https://github.com/user-attachments/assets/77d2c3e4-5523-44c3-a6f6-1b26a7f3ba6d" />

# Reflection

I had a lot more to show in class, this sprint most of the character’s animations are now complete. Arden and I spent time discussing how different animations can cancel one another and how to experiment with those interactions to keep the gameplay snappy.

We revisited the Skullgirls animation principles and looked at other examples like Hollow Knight for their tight, precise controls. The big takeaway was to aim for animations that feel instant, with no hint of “lag,” so every input registers exactly when the player expects it.

The feedback was encouraging and confirmed that I’m moving in the right direction. I’ll keep refining both the controller and the animations to create something that’s as fun and responsive to play as the games I’m drawing inspiration from.



 









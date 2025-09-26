Sprint 2
# Attacks

Implementing the attack code was pretty straightforward. I mapped a basic attack to a single button, then added conditional checks:
If the player is holding W, the character performs an upward attack.
If the player is holding S and not grounded, a downward attack plays.
The inputs all work correctly, though I haven’t set up hitboxes yet, I’m focused on getting the logic running first.

<img width="767" height="407" alt="AttackCode" src="https://github.com/user-attachments/assets/24917c82-023c-4ebb-bcc0-b6513a9daee2" />

The bigger challenge was animation blending. I need three attack types: standard, upward, downward, but at first each was wired to transition from Any State directly to its clip. That worked on the ground, but in mid air the attack animation would flash for a single frame before the controller snapped back to Jump/Fall. It looked like glitchy.

After plenty of trial, error, and a bit of late night Googling, I discovered the fix: a separate animation layer with its own weight. This lets the combat layer temporarily override the base layer, so an aerial crunch now plays in full and only returns to Jump/Fall once the attack finishes.
That tiny change completely transformed the attacks finally have the satisfying responsiveness I wanted.

![AnimatorPlayer1](https://github.com/user-attachments/assets/3dad8935-ab5b-4173-bbcf-34f201a4c704)

# The animations

I’ve been revisiting Module 7 and rewatching that Skullgirls GDC talk to refine my animation philosophy. One key lesson is anticipation, the little wind up before an action. In general animation like Disney you can afford to add as much anticipation as needed, the animations can be a little more loose and flowy, but in games it’s a balancing act: too much anticipation makes controls feel sluggish, too little and the action loses weight.

For my jump animation I’m aiming for clarity and snap:

Total length: 12 frames.

Key pose: Hit in 3 frames with a subtle wind art overlaid to give a upward impression.

Peak hold: 4 frames to give players a clear moment of lift.

Fall prep: 5 frames easing into the descent.

Because the clip doesn’t loop, it naturally hangs on the final pose until the Fall state takes over.
To keep it lively I added faint motion blur on fast moving limbs, a tiny detail, but it helps sell the speed and gives the sprite a bit of personality.

Note order of sprite sheet: Top Row 1, 2, 3, 10  Middle Row 4, 5, 6, 11  Bottom Row 7, 8, 9, 12

<img width="720" height="540" alt="BillyJump copy" src="https://github.com/user-attachments/assets/54611da7-71a7-4252-9fd8-dfc88868ad25" />




# Adding a Dash

I also introduced a short, snappy dash move. At first the player’s regular movement code overrode the dash logic, so the burst never triggered correctly. The fix was simple: add a !isDashing check to the movement function. With that in place it worked perfectly.

Rather than just bursting the player quickly across the screen, I wanted a sense of momentum with multiple trailing frames that “catch up” to the character. I created a custom animation using a sprite sheet with several overlapping poses, which gives the dash a cool drag-behind effect and makes it feel powerful and stylish.
<img width="620" height="540" alt="BillyDashSmall" src="https://github.com/user-attachments/assets/77d2c3e4-5523-44c3-a6f6-1b26a7f3ba6d" />















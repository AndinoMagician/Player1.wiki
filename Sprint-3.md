# Player Control
I have updated the player code to make him feel more responsive and enjoyable to play. At the end of my last sprint, the player had a double jump and a glide mechanic. The player could jump, then jump again, and finally glide. Initially, the glide was assigned to its own separate button, but it felt awkward and unintuitive. It really needed to be on the jump button instead. However, that setup conflicted with the double jump mechanic.

To solve this, I removed the double jump and made it so that the same button (space bar) is used for both jumping and gliding. Now, the player can press the jump button to jump, and while in the air, pressing and holding the same button initiates a glide. This felt far more natural and responsive, improving the overall player experience.

In a previous sprint, I mentioned how Metroid Dread, although a brilliant game, can sometimes feel difficult to control because of its complex button layout. The controls can be overwhelming, and that complexity may cause some players to lose interest. In contrast, Mario games are an excellent example of simplicity done well. They often use the same button for multiple actions, yet everything feels intuitive and responsive. In my opinion, striking that balance between simplicity and depth is one of the hardest parts of designing good controls.

I’ve also found that when I return to certain games after months away, complicated button layouts can make them feel almost impossible to play again. This reinforced my decision to focus on keeping my controls simple and intuitive.

After refining the jump and glide, I also introduced variable jump height, a common feature in platformers that gives players more control. Now, a quick tap of the jump button results in a small hop, while holding it slightly longer results in a full jump.

After tweaking all these values and experimenting with the jump, glide, dash, and various attack mechanics, the controller is starting to feel tight and responsive, something that “feels good in the hands.”

<img width="360" height="360" alt="BillyGlide" src="https://github.com/user-attachments/assets/5404e62f-eb87-4c6e-adeb-189cac3b0224" />


# Polish
The more I learn about game design, the more I understand the importance of polish. It’s not necessarily about high-end graphics but more about the “juice”, how the game feels moment to moment. If a character feels stiff or lifeless, even the most beautiful visuals can’t make up for that lack of feedback.

At the end of the day, every 2D character does similar things, they move across a screen, so it’s all about how those actions are presented. I constantly study other games to see how they make simple movement feel satisfying and what small details make their gameplay stand out. Little touches like screen shake, variable animations, and responsive sound effects can make a huge difference in how polished a game feels.

# Camera and shake
The camera gave me more trouble than I expected. I set up a Cinemachine camera to follow the player and give me more control options, but I ran into several issues. At first, there was a lot of shuttering, and the look-ahead feature wasn’t working as intended.

Around the same time, I also updated Unity to version 6.2, which may have contributed to some unexpected behavior. My screen shake feature worked perfectly before I switched to Cinemachine, but once I integrated it, the shake stopped showing on screen. I tried attaching the shake script to the Cinemachine virtual camera, it triggered, but still didn’t display visually.

Eventually, after deleting and recreating the Cinemachine setup, the stuttering was fixed, but the shake was still missing. With some help from AI, I added a noise channel to Cinemachine, which finally made the screen shake work again. However, it doesn’t feel quite as good as the original shake, it’s functional but lacks the same punch. I also added a small dead zone around the player to reduce jitter and make the camera movement smoother. Interestingly, adjusting the lookahead smoothing actually made things worse, so I decided to leave it as is for now.

<img width="607" height="1134" alt="Cinemachine" src="https://github.com/user-attachments/assets/7b8f818a-ae46-4cdd-b7bc-b4ef1a2439a2" />


# Audio
Sound design plays a big role in making controls feel responsive. I built a simple Audio Manager to handle all my sound effects. Most sounds are one shot events, for example, pressing attack triggers a single attack sound. However, my glide mechanic needed a different approach.

If the glide sound only triggered once, long glides would have long periods of silence. But if the sound clip was too long, it would continue playing even after the glide ended. To fix this, I created a boolean check for the glide sound effect. This allows the sound to play continuously while the player is gliding and stop immediately when they release the button.

Another interesting discovery: if you want a sound effect to loop seamlessly in Unity, it’s best to use a .wav file instead of an .mp3, since MP3 compression can cause small gaps or timing issues in loops.

<img width="724" height="871" alt="AudioManager" src="https://github.com/user-attachments/assets/212d836f-4630-49d8-98bd-e14850fce578" />

# Reflection
Overall, I’m fairly happy with how the player controller feels now. The character moves responsively, the dash feels smooth, and the screen shake adds some nice juice (even if it still needs improvement). The sound effects help make the movement and attacks feel more grounded and satisfying.

I did find Cinemachine frustrating to get working correctly, and I’m still unsure why my first setup failed while the new one worked better. But that’s part of game development—some days everything clicks, and other days you spend hours on something that should be simple.

If I had more time, I’d focus on expanding the environment, adding a parallax background for more depth, and creating enemy interactions to test the controller in a more complete gameplay loop.

Despite the frustrations, this sprint taught me a lot about iteration, player feedback, and the small technical details that make gameplay feel right.


 


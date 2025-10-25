# Player Control
I have changed the player code to make hime feel more responsive to play. At the end of my last sprint I had a double jump and a glide. So the player could jump, then jump then glide. the glide was on it's own seperate button but it felt really off. And really needed to be on the jump button. But that doesn't really work with the double jump. So I removed the double jump so the player uses the same button (space bar) to jump, then while in the air if they press and hold the jump button they would glide. This felt a lot more responsive and intuitive. I have mentioned on a previous sprint that Metroid Dred can feel hard to control due to the button layout and what is required to do certain moves. The game is brilliant but it might have lost a few players due to the controls themselves. A good example of less buttons with maxium impact is most of the Mario games. They tend to use the same button for different actions while keeping it feel intuitive to the player. In my opinion this is one of the hardest balances to get. For myself there are so many games that if I stop playing them for a while and go back to them months later it feels impossible to play due to some of the complicated button layouts and setups. 
After fixing the jump/glide I also wanted to make the jump variable. A lot of games do this and it gives the player a more control. Now if you tap the jump button a small jump is executed, if the push the jump button a little longer a full height jump is executed. 
After tweaking all the values and playing around with the jump glide along with the other mechanics such as dash, and multiple attacks the controller is starting to feel good in the hands.

# Polish
The more I learn about game design the more I am understanding the importance of polish. Not nesassarily the graphics, more the "juice" how the game feels when you play it. If the character is fairly stagnate and doesn't have any "life" to it, it won't feel great to play. At the end of the day every 2D character is similar, they move across the screen, so I am constantly looking at other games to see how they make this basic mechanic feel good and what they do to make their game stand out. 

# Camera and shake
I had a lot of issues with the camera for some reason. I made a Cinemachine camera so that it could follow the player and give me more options with control. When I first set it up there was a lot of shuttering and the look ahead option wasn't actually looking ahead. Then I came across another issue. My screen shake. Originally I had the screen shake just on the main camera and was not using Cinemachine. And everything worked great. I also updated my Unity to 6.2 around the same time. When implementing the CineMachine it removed my screen shake altogether. I placed the screen shake script on the CineMachine camera and now the screen shake actives but does not show on screen. I deleted it all and started a new Cinemachine and then my shuttering was gone but still no screen shake. My solution with the help of AI was to add a noise channel to the Cinemachine. While this now works it is not how I wanted the shake to look, it doesn't feel as good as the old shake but it now works. I added a small dead zone around the player to help the camera not look glitchy. I didn't adjust the smoothing for the look ahead as it made it worse for some reason.  

<img width="607" height="1134" alt="Cinemachine" src="https://github.com/user-attachments/assets/7b8f818a-ae46-4cdd-b7bc-b4ef1a2439a2" />


# Audio
Another area to help the control feel more responsive is the sound effects. I made a very basic audio manager that holds all the sound effects. While most sound effects are a one time event ie. press attack and an attack sound is triggered. My glide works a bit different. If it just triggers the sound once but the player is gliding for a long time the player will be gliding without any sound, or if the sound effect is long when the player finishing the glide it was still be playing the sound effect. So I created a bool for the glide sound effect so it would play while the player is gliding and stop playing as soon as they release the button. The other fun thing with unity is if you want your sound effect to loop without issues you need to use a .wav file and not a .mp3 file.

<img width="724" height="871" alt="AudioManager" src="https://github.com/user-attachments/assets/212d836f-4630-49d8-98bd-e14850fce578" />

# Reflection



 


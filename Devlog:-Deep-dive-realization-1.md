### How can I visualize audio in Unity.

For my deep dive I planned on making a prototype in Unity that showcases the effects of different audio events and also give a visual representation of what is happening.

**How will I solve this?**

For this most of the research has already been done. It is an accumulation of what has been learned during this semester and the GDT 4 semester.

**What is the result?**

First I setup the Unity project and all related FMOD shenanigans. After that I added the grass footstep events from our company project that I made. After that I wanted to work on a system that helped with visualizing the sound effects.

For this I first made a first person camera and an overview camera. I made a script that allowed you to swap between the camera on a keypress. After having the camera swap I added a gameobject and a sphere around it. This was to indicate the audio emitter and the range of the audio. I then made it so that the gameobject is only visible in the overview camera. https://i.imgur.com/xFoMo5L.png

After that I wanted to make the sound emitter move so that I could showcase the effects of directional audio. For this I made a script that could dynamically move a gameobject between two points and added a smooth-in and smooth-out animation to it using coroutines.

https://i.imgur.com/K2y0MGl.png https://i.imgur.com/hSNByne.png

This gave me a system that allowed me to move gameobjects from point A to B and also have the cam switch mechanic to visually showcase what the current location and range of the audio emitter was.

**What is the quality of the result?**

I am happy with the quality. It does what I set out to accomplish with this system and it allows a user to both have an in-game view / version of the sound effect while also being able to see the behind the scenes things.

**What is next?**

Next for my deep dive I want to add more events that can showcase different feelings / effects. Additionally I want to add a bit more visualization to the project to give it a bit more polish and life.
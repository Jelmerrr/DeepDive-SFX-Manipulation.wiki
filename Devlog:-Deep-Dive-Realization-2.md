### How can I create different feelings from the same sound?

This devlog is a continuation of Deep dive realization 1

The next step for my deep dive is to create a system that can provide different feelings while maintaining the same base sound. For this I wanted to have different events and allow the player to switch between them and the audio should update dynamically.

**How will I solve this?**

For this most of the research has already been done. It is an accumulation of what has been learned during this semester and the GDT 4 semester.

**What is the result?**

After having the initial implementation of the visualization and movement script I went and started working on the sound event system further. I got feedback about my first iteration of the deep dive realization from my semestercoach. With that feedback in mind I set up multiple events that showcased the difference of what is possible with the same sound file. I started setting up a 2D event (without any audio attenuation), a 3D event with soft steps and a 3D event with more bass added on the sound. The base file is the same however with these three different events a player can still have a different experience.

https://i.imgur.com/SB8DsUi.png - 2D event in FMOD

https://i.imgur.com/MduXlaA.png -3D soft event in FMOD

https://i.imgur.com/FR6CsfI.png - 3D harsh event in FMOD

After having the events setup I made a system in Unity that allows me to switch between each sound dynamically whenever the player wants to. https://i.imgur.com/RCNwUDW.png switch in Unity.

**What is the quality of the result?**

The added sound effects are what I desired to accomplish as a example. There is now a rough outline for the deep dive project and now the final polishing can happen. I am happy with the current state and it showcase what is possible quite well.

**What is the next step?**

The next step is to improve the current event system, add a few more options and maybe some more player friendly polish. Additionally I plan to include a small manual highlighting what is going on and why.
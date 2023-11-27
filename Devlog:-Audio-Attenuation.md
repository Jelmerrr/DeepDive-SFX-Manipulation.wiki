### What is audio attenuation and how can I implement it to enhance immersion?

The current implementation of the SFX in the game feels very static still, even though it is somewhat alleviated due to variance in sounds used there is still room for improvement. While researching potential ways to do this improvement I came across audio / object attenuation.

Attenuation allows me to create more immersion in the game through adding sounds in a 3D space rather than playing them directly.

**How will I solve this?**

To solve this I plan on doing research regarding various topics related to both audio attenuation as a concept and how to include it in our project.

https://www.youtube.com/watch?v=GD-p6mbo5Z4 is a nice youtube video which covers basics of audio attenuation and what FMOD is capable with them.

https://www.youtube.com/watch?v=fph8B0CSbNQ and this video helped with a bit more modulation regarding volume and saturation.

https://www.fmod.com/docs/2.01/studio/glossary.html#spatializer-effect is the FMOD documentation related to spatializing sound in a 3D space which combines the attenuation with distance.

**What is the result?**

The first step was to rework how the events were setup in FMOD. Before they were stated as 2D events but to make 3D distancing work I obviously needed them to be 3D events. Luckily this did not take much time.

Making a 3d event in FMOD automatically adds the spatializer modulation module. https://i.imgur.com/3lwGUwq.png This can module can be used to both determine the rate at which the audio will fade but also the distance. After that some additional automation is added to improve the effect https://i.imgur.com/YdfVzuA.png The automation is based on distance which is a built-in FMOD parameter that automatically communicates with Unity. https://i.imgur.com/2ONtDBI.png

**What is the quality of the result?**

Adding the 3D attenuation helps with the immersion in the game. Now sound effects are played relative to the player camera which provides better feedback and a more richer experience. The changes have been reviewed by group members who liked the changes and agreed with the reasoning behind adding attenuation.

**What is the next step?**

Audio attenuation is a supplementary addition to the overall sound design for a game. This means that the effect of this addition will only be more noticeable the more is added.
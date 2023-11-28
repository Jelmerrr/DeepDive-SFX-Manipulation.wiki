## Which effects can be added to a sound file and what is the result of those.

In the world of sound design there are various effects and tricks people use to enhance any given sound. Through the use of these effects different feelings or thoughts can be attached to a sound. Effects can also help make sounds feel more realisitc, add more nuance to a soundscape or give better feedback based on any given game state. This deep dive focuses on three of the most commonly used effects in sound design: Equalizing, Reverb and Delay.

### What is EQ?
An equalizer or EQ for short is a module that can modulate the amplitude (volume) of different frequencies. Through the use of highpass and lowpass filters a sound designer can choose to make certain frequency ranges sound louder and others sound more softer. This can be used for various effects but is mostly used to increase the harmonics of a soundscape and make everything more balanced. EQ can also be used to filter out unwanted frequencies present in a given recording. However do keep in mind EQ can not magically fix everything.

[Showcase EQ](https://www.youtube.com/watch?v=ZfB2JUcREaI)

### How to implement EQ in FMOD?
Implementing EQ in FMOD is straightforward if you understand what EQ is. Under the audio track right click to add the "Multiband EQ" effect.

![Multiband EQ](https://i.imgur.com/QNYwbqs.png)

When selected it will give a graph with at the bottom a few points you can select ranging from A to E. These points are filters, upon creation FMOD will ad a basic lowpass filter that filters out the higher frequencies. You can dynamically adjust these filters and mess around with them to create the effect you desire.

![Crazy EQ](https://i.imgur.com/iJYs1af.png)

### What is reverb?
Reverb attempts to immitate sound reflecting off of different surfaces and back into our ears. Reverb is integral when it comes to creating an immersive and realistic soundscape. In most use cases, reverb is used to create a sense of depth through this immitation of reflection. Reverb has both a dry and a wet component. The dry sound of reverb is the original sound without reverb. The wet sound is the sound with the reverb attached to it. You can carefully adjust how dry or wet the reverb should be to immitate the room your sound is played in.

### How to implement reverb in FMOD?
Similar to EQ reverb is added as an effect on the audio track. However reverb has a lot more knobs to play around with as a sound designer.

![insert reverb](https://i.imgur.com/R2zwRrc.png)

When the reverb effect is added you can adjust various parameters. As mentioned before the wetness or dryness can be adjusted but additionally things such as decay or gain are also available to be tinkered with.

![reverb](https://i.imgur.com/eELKWMG.png)
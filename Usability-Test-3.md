## Picking up from last week
Last week I had a static prototype built with HTML and CSS. I made the decision that it would be too much too both focus on the rithm CC's and program the light, so I decided to only work out the lights for now and add the CC's later based on the feedback I've got and the feedback from others.

## Setup 
Because almost everyone had a video where no real interaction is possible we could just share our own screen to test our prototype. However I noticed that this severely dropped the frame rate. This could mean that small details could be lost, so I decided to give her the link so she can watch it in her preferred browser, while still sharing my screen so everyone else can watch it, but in lower quality.

## Changes to my concept
Based on last weeks test and my personal tests I've changed some things about my concept. 

### Direction
When something happens in screen the whole border lights up. When something happens off screen you'll see that on one of the edges.

### Intensity
Marie said that the light intensity could also mean something, so when a sound is louder the intensity is (often) higher too. Not always however. I also look at the importance of the sound. Sometimes a sound has the same volume but is more important for the scene, like a pin device rejecting a purchase.

### Including rithm
I had to drop the rithmatic CC's due to time constraints, but I still wanted to do something with it. I realised that the light indicator also could display rithm if handled properly. I thought it might be a good idea to combine both the directional sound indiactors and the ritmatic translation of music. When music plays you would simply see that through the indicators and when it comes from a different direction you could also see that.

### Pick up ever pitch of sound
I first tested with just adding 1 sound indicator per sound. So When someone is talking you'll see a light indicator for just a few seconds. But I then remembered that Marie thought it was interesting that there were pauses between sentences in the podcasts. Other testers had some examples about that. I thought it might be interesting if it would instead react to every pitch of sound. The lights last for exactly the duration of the sound. This way you can see how someone talks and it also works for displaying rithm.

### Binding colors
Marie told me to drop the color binding idea because it could be confusing when introducing new characters. I still wanted to give it one last try though. I now have one color for all side characters (yellow) and the main characters each have their own color. I've picked yellow for the side characters an white for the FX because both are more neutral colors. Previously Marie said that green is a bit mysterious. I wanted to ask if a legend would be nice to have.

![ezgif com-optimize](https://user-images.githubusercontent.com/33430653/81072628-b47dff80-8ee6-11ea-97bf-5356db4c7a2e.gif)

GIF is of pretty bad quality because GH only allows 10MB files. Pay close attention to the bottom. You'll see the light flickering there and sometimes around the screen.

## The final test
### Sound indicators
#### Clarity
It is clear what the different indicators mean, but only after the first 30 seconds. This is to be expected, because the user needs some time to adapt to the new interface. Displaying sound-indicators while talking is still a bit abstract and should not be the primary focus point.

#### Lack of focus
Marie said that doing both sound effects, music and dialogue is a bit too much for one indicator. Initially I thought to drop the dialogue then, because she finds the sound effects more fun and add immersion to the story. However, after a talk with my lecturer Koop Reinders, I decided to add a switch instead where Marie can manually switch between dialogue and sound effects/music.

#### Border size
The border size is just right.

#### Light intensity
The intensity for conversations and sound effects is sometimes too intense when it happens on-screen (lights up full border).

#### Color binding
Color binding for characters can be a good fit, but right now it's still hard to see who says what. Adding a legend would be too distracting and requires too much attention to keep track of the colors. Colored closed captions can be synchronized with the indicators to limit cognitive load.

## My last iteration
For next week I want to add a switch so Marie can change if she wants to see FX or dialogue sound indicators. I also want to add some text CC's and include fun effects. The colors from the lights should be the same as the CC's when dialogue is turned on.

Some of these changes are already implemented! See the [live link](https://web-design-cc.herokuapp.com/) for the end result.

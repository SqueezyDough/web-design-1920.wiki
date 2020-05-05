## Picking up from last week
Last week I've met Marie for the first time. She told a lot about herself and I learned a lot about what is problematic with CC's at the moment. I wanted to base my concept on what I heard last week and the answer she gave to Reinier gave me a good starting point.

## Concept
Marie said that it sometimes is hard to follow where sound comes from and who is talking. When someone talks off screen Marie can recognize his/her voice like we can. So when she sees the closed caption she doesn't know who said that, unless the name is included in the CC. Also if an explosion happens off screen and everybody starts looking at one direction, Marie doesn't know what has happened unless it is well described in the CC.

The idea to add a border around the video where you could see where a sound is coming from. I didn't know yet if that sound should also include sound effects. I wanted to use the green/blue dot to react to music. The dot would become bigger or smaller based on the rithm of a track.

![concept](https://user-images.githubusercontent.com/33430653/81061825-51d03800-8ed5-11ea-839c-0a0c1048a446.png)

This was my first draft created in sketch. I had to quickly make a prototype because Marie had to leave 2 hours earlier. I quickly made it in HTML and CSS to, because I thought if it would actually move the idea comes off better. The lights didn't sync with the video however. I didn't get enough time to fix that. It didn't have the captions yet.

For this meeting we decided that the interpreters wouldn't share their camera to us, because it's only important that we see Marie and not the interpreters.
I've tested the following features:

## Directional sound indicators
I chose to use sound indicators to show where a sound is coming from. The sound reacts on voice.

### Colors
#### A static color
We talked about the use of colors for the sound indicators. I currently use green. Marie uses this green for her own personal website and I thought this would make the site more personal. However Marie said that colors can sometimes be interpreted to mean a specific thing. Green could also be seen as mysterious while it doesn't intend to be mysterious. 

#### Dynamic colors
I proposed that it could be nice if each character had there own color and I wanted her thoughts on that. She first said that that could be an interesting addition. It eliminated the current problem that people think it it mysterious or whatever, because it is more explicit that that color is for that character. I then asked her what should happen if a new character would be introduced, wouldn't that be confusing? She agreed and immediately told me to drop this idea.

#### Speed and intensity
We have also talked about how the lights should behave. Loud sounds should also have brighter intensity. Light could also extract emotion. A light that quickly appears could communicate danger. A light that starts dimmed and then becomes bright could be a difference it voice pitch.

## Rithmatic closed captions
Marie told us that sound waves are a bad indication for her because loudness of sound is still abstract. Its better to focus on rithm instead. I wanted to add rithm to the closed captions when a song is playing. I proposed this idea to her. I first though of a dot that reacts on rithm. Marie then talked about it might be better to do it in karaoke style, where you see a small dot to indicate what you need to sing and words can be stretched, like Faaaaame. I liked this idea, but she immediately added I probably would be doing too much. 

### Adding emoji's
The music in New Kids turbo says something about the characters. It is a more aggressive style of music. I therefore thought it could be nice if an emoji could display the style of music. For instance a cool emoji for hip hop music. Marie didn't like the idea however, because emoji's can mean different things.

## Steps for next week
Next week I want to make this concept dynamic, so the lights syncs with the video. This is probably a big job. because I have to write some javascript and add a CSS grid, so I have to drop the rithmatic CC's for now. I also want to test if I can bind the colors with the characters. Marie told me to drop the idea, because it might be confusing when a new characters joins, but I still want to try it out before I drop it completely.

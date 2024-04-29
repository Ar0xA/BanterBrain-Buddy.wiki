This page explains some basics of working with BBB and integrating it with other softare.

## OBS

### How do I make the bot talk on a separate to control audio channel?
You can do this in two ways. The most flexible way is by adding virtual audio devices in Windows using VB-Cable  explained here [Seperate audio inputs for BBB](https://github.com/WhiskerWeirdo/BanterBrain-Buddy/wiki/How-do-I/_edit#how-do-i-make-seperate-audio-inputs-for-bbb-thats-seperate-from-obs). The _easiest_ way is to use the OBS audio Application Audio Capture feature and add BBB. For more details on how to do this, see this example: 

[![Application audio capture](https://img.youtube.com/vi/XUa7mrpIFoE/0.jpg)](https://www.youtube.com/watch?v=XUa7mrpIFoE)


### How do I make a PNG or picture move when the bot talks?
You do this using audio input that reacts to the voice. For this to work correctly you already need to have BBB set to an audio input that is not the same as your own microphone. The easiest way is to use the OBS plugin [Move Transition](https://obsproject.com/forum/resources/move.913/) plugin. How to do this you can see here: 

[![Move Transition](https://img.youtube.com/vi/vsRlOkyVqU4/0.jpg)](https://www.youtube.com/watch?v=vsRlOkyVqU4)

## Live2D

### How do I make the bot model mouth move with just audio input?
For this you need to already have installed VB-Cable explained here [Seperate audio inputs for BBB](https://github.com/WhiskerWeirdo/BanterBrain-Buddy/wiki/How-do-I/_edit#how-do-i-make-seperate-audio-inputs-for-bbb-thats-seperate-from-obs)  to create a seperate audio source. For the audio output in BBB then select this VB-Cable output source. In Live2d then set the mouth movement to that audio source. This is explained here:

[![Audio only mouth in live2d](https://img.youtube.com/vi/yvDuogklhAY/0.jpg)](https://www.youtube.com/watch?v=yvDuogklhAY)


## Controlable audio inputs

### How do I make seperate audio inputs for BBB thats seperate from OBS
For that you use [VB Audio](https://vb-audio.com/Cable/). This creates 1 for free or more if you donate, seperate Windows audio devices. These can then be used in OBS or any other software. This can be a little complex to configure so see how do do that here:

[![VB-Audio cable](https://img.youtube.com/vi/Z-GnOZhaXTk/0.jpg)](https://www.youtube.com/watch?v=Z-GnOZhaXTk)

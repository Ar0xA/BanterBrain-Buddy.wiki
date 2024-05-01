This page explains some basics of working with BBB and integrating it with other softare.

## OBS

### Make the bot talk on a separate to control audio channel?
You can do this in two ways. The most flexible way is by adding virtual audio devices in Windows using VB-Cable  explained here [Seperate audio inputs for BBB](https://github.com/WhiskerWeirdo/BanterBrain-Buddy/wiki/How-do-I/_edit#how-do-i-make-seperate-audio-inputs-for-bbb-thats-seperate-from-obs). The _easiest_ way is to use the OBS audio Application Audio Capture feature and add BBB. For more details on how to do this, see this example: 

[![Application audio capture](https://img.youtube.com/vi/XUa7mrpIFoE/0.jpg)](https://www.youtube.com/watch?v=XUa7mrpIFoE)


### Make a PNG or picture move when the bot talks?
You do this using audio input that reacts to the voice. For this to work correctly you already need to have BBB set to an audio input that is not the same as your own microphone. The easiest way is to use the OBS plugin [Move Transition](https://obsproject.com/forum/resources/move.913/) plugin. How to do this you can see here: 

[![Move Transition](https://img.youtube.com/vi/vsRlOkyVqU4/0.jpg)](https://www.youtube.com/watch?v=vsRlOkyVqU4)

## Live2D

### Make the bot model mouth move with just audio input?
For this you need to already have installed VB-Cable explained here [Seperate audio inputs for BBB](https://github.com/WhiskerWeirdo/BanterBrain-Buddy/wiki/How-do-I/_edit#how-do-i-make-seperate-audio-inputs-for-bbb-thats-seperate-from-obs)  to create a seperate audio source. For the audio output in BBB then select this VB-Cable output source. In Live2d then set the mouth movement to that audio source. This is explained here:

[![Audio only mouth in live2d](https://img.youtube.com/vi/yvDuogklhAY/0.jpg)](https://www.youtube.com/watch?v=yvDuogklhAY)


## Controlable audio inputs

### Make seperate audio inputs for BBB thats seperate from OBS
For that you use [VB Audio](https://vb-audio.com/Cable/). This creates 1 for free or more if you donate, seperate Windows audio devices. These can then be used in OBS or any other software. This can be a little complex to configure so see how do do that here:

[![VB-Audio cable](https://img.youtube.com/vi/Z-GnOZhaXTk/0.jpg)](https://www.youtube.com/watch?v=Z-GnOZhaXTk)

## LLM GPT

### Make the LLM give longer responses
By increasing max-tokens in the settings you are increasing the _chance_ for longer responses. Do note that this is not a guarantee and the LLM will still respond to what it thinks is most natural. Understand that tokens roughly represent words and that increasing max-tokens does mean an increased price per call to the API if you are on a pay-as-you-go subscription. Each LLM also has a max length that you cannot pass.

### Make the LLM respond more natural
A big part of making the LLM respond more natural or generate more diverse texts is being descriptive enough. Include words to use or not to use or known famous people to imitate. Try describe the personality you are looking for instead of stating it.

Bad role text:

`be funny and cheery`

Better role text:

`You are Jack, a Twitch streaming companion for viewer interaction and comic relief. You are pretending to be a rough american redneck, though you are not racist. When possible use well known American proverbs and language instead of english. Don't use swear words but replace them by funny or silly made up words. Your catchphrase is "And Bob's your uncle!" When seeing names try make a silly pun about the name that is over the top American."`

### Make BBB have a unique personality with a role text
Be descriptive more than setting specifics. If you really have no idea, you can also ask an AI for examples with prompts like:

`Suggest a new and unique roletext description to use in the chatgpt API for a streaming companion to engage and entertain viewers. Start with "you are -name-" and describe it in such a way that chatgpt has an idea of how the  personality should respond to adds value to the streamer. Pick a unique personality and understand that it has to be comedic value which can also be neutral or negative. The emphasis needs to be on being an entertaining companion. Try keep it below 5 sentences.`
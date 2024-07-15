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

## Windows Native Speech Recognition

### Install Windows Native speech recognition
Having a voice installed does not automatically install speech recognition in Windows. To install a Windows Native speech recognition voice you:
1.	Open the Control Panel on your Windows computer.
2.	Navigate to the "Ease of Access" or "Accessibility" section.
3.	Look for the "Speech Recognition" or "Speech" option and click on it.
4.	In the Speech Recognition settings, you should see an option to "Set up Speech Recognition" or "Start Speech Recognition".
5.	Click on the setup option and follow the on-screen instructions to set up speech recognition on your computer.
6.	During the setup process, Windows will guide you through training the speech recognition engine by reading a series of phrases.
7.	Once the setup is complete, the speech recognition engine should be installed and read

## Controlable audio inputs

### Make seperate audio inputs for BBB thats seperate from OBS
For that you use [VB Audio](https://vb-audio.com/Cable/). This creates 1 for free or more if you donate, seperate Windows audio devices. These can then be used in OBS or any other software. This can be a little complex to configure so see how do do that here:

[![VB-Audio cable](https://img.youtube.com/vi/Z-GnOZhaXTk/0.jpg)](https://www.youtube.com/watch?v=Z-GnOZhaXTk)

## LLM GPT

### Make the LLM give longer responses
By increasing max-tokens in the OpenAI or "response length" in the Ollama settings you are increasing the _chance_ for longer responses. Do note that this is not a guarantee and the LLM will still respond to what it thinks is most natural. Understand that tokens roughly represent words and that increasing max-tokens does mean an increased price per call to the API if you are on a pay-as-you-go subscription. Each LLM also has a max length that you cannot pass.

### Make the LLM respond more natural
A big part of making the LLM respond more natural or generate more diverse texts is being descriptive enough. Include words to use or not to use or known famous people to imitate. Try describe the personality you are looking for instead of stating it.

Bad role text:

`be funny and cheery`

Better role text:

`You are Jack, a Twitch streaming companion for viewer interaction and comic relief. You are pretending to be a rough american redneck, though you are not racist. When possible use well known American proverbs and language instead of english. Don't use swear words but replace them by funny or silly made up words. Your catchphrase is "And Bob's your uncle!" When seeing names try make a silly pun about the name that is over the top American."`

### Make BBB have a unique personality with a role text
Be descriptive more than setting specifics. If you really have no idea, you can also ask an AI for examples with prompts like:

`Suggest a new and unique roletext description to use in the chatgpt API for a streaming companion to engage and entertain viewers. Start with "you are -name-" and describe it in such a way that chatgpt has an idea of how the  personality should respond to adds value to the streamer. Pick a unique personality and understand that it has to be comedic value which can also be neutral or negative. The emphasis needs to be on being an entertaining companion. Try keep it below 5 sentences.`

### Use Ollama the local LLM
**Note**: running local LLM is kind of technical and not simple. It also requires some significant resources depending on the model you use. If you are into tweaking stuff, it's also a lot more configurable than ChatGPT

**Note:** You can use any model you want really as long as you use Ollama, BBB will be able to talk to it.

**Note:** Local does not have to mean the same PC, you can run this on a 2nd PC outside of your gaming system if you have a strong enough system.


Running Ollama means you have your own local GPT which means you don't have to pay for usage. The suggested model for BBB is llama3-8b which has the following requirements:

- RAM: Minimum 16GB memory for Llama3-8B
- GPU: Powerful GPU with at least 8GB VRAM, preferably an NVIDIA GPU with CUDA support.
- Disk Space: Llama 3 8B is around 4GB

You install it on Windows by going to [https://ollama.com/download/windows](https://ollama.com/download/windows) download the Windows launcher and install it. After installation you will have a running Ollama but no models yet. 

You can see if its active by looking in the taskbar. You should see a little Llama there 
![image](https://github.com/WhiskerWeirdo/BanterBrain-Buddy/assets/163717269/fe3cda92-b57a-42e2-b7f4-24bc40f4ef1a)

Open a command prompt and tell it to run your model:
`ollama run llama3`

This will download and then install the llama3 model. Once it's installed it drops you in a prompt to chat to the model:

![image](https://github.com/WhiskerWeirdo/BanterBrain-Buddy/assets/163717269/a268ba8f-75f7-474e-b5b6-b58c4d55b3c1)

You can try it out there if you like it!

After that, if you start BBB, go to the settings it should detect that you have Ollama installed and will fill the boxes with the known models. Be sure to configure the response length if you think its too short or too lengthy! If you run Ollama on another system or port you will have to configure the URI.

Close the settings window, and in the Streaming Settings then select Ollama instead of ChatGPT and there you go! You now use a local LLM instead of ChatGPT.

![image](https://github.com/WhiskerWeirdo/BanterBrain-Buddy/assets/163717269/da415e62-83fb-47d0-8f9c-2c54fb41979c)

# Installing the game

- Install `git` for your OS: https://git-scm.com/downloads
- Go to the Github project: https://github.com/Rubiksman78/RenAI-Chat
- Go to `Releases` and download:
   - `RenAIChat-game-version.zip`
   - `RenAIChat-version.zip` from the Drive link
- Unzip `RenAIChat-game-version.zip` wherever you want

## Setup the main script

- Unzip `RenAIChat-version.zip` at the location you want
- Download the Tortoise TTS models on this [drive](https://drive.google.com/file/d/1yAoG1cl5gEwa1thcTi-Mwma5AIaWCQxN/view?usp=sharing) if you want to use it and put the two folders inside the zip in your folder `C:/Users/YourName/.cache/`
- Double click `run.bat` to launch the `main.py` and begin to play
- If you want to customize the voice, check the README

# Explanation of the inputs:
   - ***Game Path***: the absolute path of where you put RenAI Chat
   - ***Launch Yourself***: `No` if you want RenAI Chat to open automatically, `Yes` if you prefer to launch it yourself after the message `Waiting for connection...` appears in terminal (don't need `game_path` in the latter)
   - ***Use TTS***: use speech generation with the chatbot
   - ***TTS model***: model used for voice cloning (YourTTS or Tortoise-TTS)
   - ***Chat model***: which model size you want to use for chatbot (see this [page](https://github.com/Rubiksman78/RenAI-Chat/wiki/Install-Pygmalion-locally) for more details about what size is appropriate for you), read next section to add models correctly
   - ***Use Speech Recognition***: enable recognition of your own voice to do speech to text when chatting
   - ***Voice Sample(Tortoise)***: reference samples for Tortoise
   - ***Voice Sample (YourTTS)***: reference voice for YourTTS
- Submit and play (no need to launch RenAI Chat yourself if you didn't use `Launch Yourself`)! 

# Update new versions

To update to versions, you'll just have to:
- Double click `update.bat` if there is a new version announced, you won't need to download the zip again thanks to this
- Download the latest `RenAIChat-game-version.zip` in `Releases.

# How to add new Pygmalion and other chatbot models now

- On Huggingface website go to the model page, for example `https://huggingface.co/PygmalionAI/pygmalion-2.7b`

- Follow the instructions to download the model like this on your Command Prompt or Powershell opened wherever you want:
```
git lfs install
git clone https://huggingface.co/PygmalionAI/pygmalion-2.7b
```
- Once the download is finished, put the folder created in `chatbot_models` in the RenAIChat folder. You will be able to choose it in your next login !

# Common notes
Your antivirus might block the execution of the bat files but it is a common issue. All the code is available here for transparency.
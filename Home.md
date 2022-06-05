# Welcome to the Rosie2.0 wiki!
## Google Assistant instructions
1. Make sure the google credentials and key are up to date if not run the google-oauthlib-tool
```
google-oauthlib-tool --scope https://www.googleapis.com/auth/assistant-sdk-prototype \
      --save --headless --client-secrets $$client_secret_path/client_secret.json
```
2. Call the ngork node 
```
./Downloads/ngrok http 5000
```
3. Go to Dialogflow https://dialogflow.cloud.google.com and add your fulfillment to the Rosie 2.5 agent (copy-paste the https link) and add /webhook at the end
4. activate your webhook (and roscore)
```
source flask/bin/activate
python processWebhook.py
```
run the sample. Remember you might have to activate the test app from Dialogflow integration>Action Builder.
```
python textinput.py  --device-model-id pi3-1df9f-rosie2.5-ffbuhg --device-id pi3-1df9f-rosie2.5-ffbuhg
```
or 
```
googlesamples-assistant-pushtotalk --project-id pi3-1df9f --device-id pi3-1df9f-rosie2.5-ffbuhg
```
**P.S.** Make sure the right mic is selected. The virtual machine likes to change the default settings for some reasons 
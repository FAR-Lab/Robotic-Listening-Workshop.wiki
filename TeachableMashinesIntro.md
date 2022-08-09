# Audio ML Workshop: Teachable Machines

# Getting Set-up
1. Start by navigating to ``https://teachablemachine.withgoogle.com/train`` and clicking on "Audio Project". 

![tm-newproject](drawings/images/tm-newproject.png)

2. Under the "Background Noise" tab, there are two buttons: "Mic" and "Upload". This is where you can start recording samples for your machine learning model. This tab specifically cannot be removed from your teachable machine's project since its how the model recognizes your classes that differ from the surrounding ambient noise. Start by clicking "Mic" when you're ready.
   
![tm-backgroundnoise](drawings/images/tm-backgroundnoise.png)

3. Once you've selected your laptop's microphone, click "Record 20 Seconds" and let Teachable Macines record background audio. Then, click "Extract Sample" which will splice the 20 second audio clip into 20, 1 second samples for the model to train on.

![tm-extractsamples](drawings/images/tm-extractsample.png)

# Teaching your Model

4. Now for the fun part. Under "Background Noise", there's "Class 2" as well as an "Add a Class" button. Once you have in mind what you'd like your ML model to regonize, find various samples of that sound. Then, if the sound is a snap for example, make sure to click the pencil icon and rename "Class 2" to "Snap" or whatever sound you're recognizing. This could be multiple different snap sounds or just people talking. 

5. Once you have your various audio samples ready, click "Mic" and then "Record 2 Seconds". Play your sound into the microphone during these 2 seconds, after which click "Extract Sample" to chop them into 1 second samples for the model to recognize. Teachable Machine's requires 8 of these samples minimum so you'll need to record 2 seconds of audio 4 times to reach 8 samples! Be purposeful with your samples, if possible make each sound unique from the last but still representative of the sound you'd like to recognize for maximum efficacy. 

6. If you'd like to add more classes for your model to recognize now is the time! Just click "Add a Class" and repeat step 5.

7. When you're ready, get excited, it's time to train your model! Click "Train Model" and let Teachable Machine do its work. 

![tm-trainmodel](drawings/images/tm-trainmodel.png)

8. Once the model is trained, you'll see an new panel labeled "Preview". This will preview your model's recognizing ability, taking your current microphone's audio as input. Pay attention to the probabilites of each class, if your model doesn't recognize your sound with relatively high probability, consider going back to step 5 and picking different samples! 

![tm-preview](drawings/images/tm-preview.png)

# Saving your Model

9. It's time to export your model. Click "Export Model", then towards the top select the "Download" option. Then click "Download my model". This will download a zip file with everything you'll need to use your model locally on a robot. Great job!

![tm-downloadmodel](drawings/images/tm-downloadmodel.jpg)
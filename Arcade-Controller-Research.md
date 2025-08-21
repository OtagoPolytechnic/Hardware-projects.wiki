## Software options for mapping arcade buttons

- Antimicrox (Used by previous group)
- Retrobat (Also handles emulation)
- JoyToKey (Paid service but provides best support)

## What software was chosen?

We decided to go with JoyToKey over the other options as it was easier to use, allowed us to associate button profiles with apps and works consistently without overriding button profiles.

## Previous iteration

Previously AntimicroX had been used for this and was described as "extremely unreliable to use consistently. It often reloads profiles whenever it feels like it" now that we are using JoyToKey none of this is an issue. Previously there was a lot of work around needed and coding solutions for loading button profiles, but now they load when associated app is opened.

## Other options

Retrobat was another option we briefly explored but it didn't work for us as it was more of an all in one app rather than a way for us to map controls. After seeing this we decided it would be better to make our own front end application and just use a dedicated software for mapping like JoyToKey.

## How to set up JoyToKey

When you open the app you'll have this screen where you can assign buttons and make profiles, click create to make a new profile or select an existing one.

You will only need to make a new profile if your game uses different/extra inputs other than X, Y, B, A, R1, R2 (simulating an xbox controller)

<img width="902" height="570" alt="image" src="https://github.com/user-attachments/assets/1b095db3-d1c4-451b-9b96-99341af02bd1" />

When you click on any button function this screen will come up, click the box saying 'Shift' in the screenshot provided and press the button you want to map there.

<img width="1184" height="719" alt="image" src="https://github.com/user-attachments/assets/ffb2438d-1a60-4958-8bf7-3a00463e9c28" />

Continue to do this for every button you want to use and then save your profile.

## Using JoyToKey
Once your profile is all set up (or using an existing one) here is how to associate it with an app.

Click into Settings in menu at the top and go to "Associate Profiles with Target Applications". You'll be met with this screen

<img width="1027" height="585" alt="image" src="https://github.com/user-attachments/assets/cc5039d5-cd09-4786-a177-0e4d4788131a" />

Click Add at the bottom left to associate a new one

<img width="707" height="493" alt="image" src="https://github.com/user-attachments/assets/c3d2707c-5c02-4b8f-a457-80c50dde3e59" />

From here select the profile you want to use from the drop down. Once you've done that, open RetroArch ( or whichever app launches your games ) and just have it open in the background. Once you've done this and have your profile selected click "Capture Application Info..." on JoyToKey, this will minimize JoyTokey and give you a few seconds to open into the app you want to associate. If you've done this right you should see the file path loaded in and just press "Ok"

Your button profile should work without the need to run JoyToKey every time.

If this all worked properly your app should now be associated with your button profile.:^)







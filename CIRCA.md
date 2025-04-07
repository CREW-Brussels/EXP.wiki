CIRCA (Crew InteRaCtive Archive) is a way for recording LBX performances into Unreal, baking them into a standalone application which can be used for playback with or without VR headset.

>CIRCA is still going under a bit of refactoring, in particular regarding the UI/UX to replay in VR.

![CIRCA_GIF_vf](https://github.com/user-attachments/assets/fa80f8b4-c44d-4c81-8e56-f733eb23fecf)

# How to use CIRCA in a project?

### RECORD

1. Download CIRCA Plugin (Link coming)

2. In your scene that needs to be recorded:
* Change the Game Mode Class of your scene in World Overridden
* Change it to **BP_CIRCA_Record_GameMode**

![Screenshot 2025-04-02 154344](https://github.com/user-attachments/assets/bd06c6b0-39e0-413e-bdb1-a2f8e3a33f5a)

> Additional note: If you are using VR, and in that case our CREW XR Template (link coming), you should:
> * Create a new Game Mode in World Overridden, from GameModeBase
> * Edit it 
> * Go to: File > Reparent Blueprint > **BP_CIRCA_Record_GameMode**
> * Player State Class: BP_XR_PlayerState
> * Default Pawn Class: create new blueprint class pawn, Reparented from BP_XR_Player. Here we're naming it BP_XR_CIRCA_Player.

> ![Screenshot 2025-04-02 163434](https://github.com/user-attachments/assets/1c8e825f-8cdb-460c-88b4-e139d758ca4e)


3. Change Net Mode as: **Play as listen server**

![Screenshot 2025-04-02 161911](https://github.com/user-attachments/assets/1dc533b8-5fb3-448e-8660-97cfebdc8a94)

4. For **every movable element that needs to be recorded**: 

Add the component **CIRCA_Recorded**

![Screenshot 2025-04-02 164031](https://github.com/user-attachments/assets/0388d8a7-0d3c-494b-91ea-b2b2a7a89aed)

>In the case you have a VR Player, also add the component in BP_XR_CIRCA_Player created earlier.

5. Use key R to Record the scene and E to End the Recording

### REPLAY

1. Duplicate the level and open it 

2. Change the Game Mode World Overridden, to **BP_CIRCA_Replay_GameMode**

3. Open the Sequencer and drop the scene level sequence in the scene

**In details -> add Tag: CIRCA**

![Screenshot 2025-04-03 121817](https://github.com/user-attachments/assets/2e82098c-a103-4028-9920-a51072f6ee17)

### Package the project into an app

1. In Editor -> Project Settings -> Maps & Modes

Change the default map to the CIRCA Player map you last created:


![Screenshot 2025-04-03 144807](https://github.com/user-attachments/assets/d457f21d-d68a-4c7c-a5ba-ba54228d6e7f)

2. Package your project for Windows, no additional settings have to be modified

![Screenshot 2025-04-03 145005](https://github.com/user-attachments/assets/2c2b650d-ba8e-4e7f-8604-4999b0c7fc53)

-> You should now have a working app 


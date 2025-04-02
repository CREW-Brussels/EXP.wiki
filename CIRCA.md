CIRCA (Crew InteRaCtive Archive) is a way for recording LBX performances into Unreal, baking them into a standalone application which can be used for playback with or without VR headset.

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

3. 
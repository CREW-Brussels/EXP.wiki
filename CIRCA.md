CIRCA (Crew InteRaCtive Archive) is a way for recording LBX performances into Unreal, baking them into a standalone application which can be used for playback with or without VR headset.

# How to use CIRCA in a project?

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
> * Default Pawn Class: BP_XR_Player

![Screenshot 2025-04-02 160419](https://github.com/user-attachments/assets/3c163287-e5a2-4e20-ad03-b0bbeb27a819)

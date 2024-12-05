How to set up a new multiplayer project properly? (updates to come in december 2024)

  

*   Download ![](https://t9012172487.p.clickup-attachments.com/t9012172487/c8fa8080-01a1-4c99-bfc8-bf5d463b8f24/image.png)[**VRTrackingDemo**](https://github.com/CREW-Brussels/VRTrackingDemo)
*   Add [CREW\_snail](https://github.com/CREW-Brussels/CREW_snail.git) and [CREWVRTracking](https://github.com/CREW-Brussels/CREWVRTracking) to the Plugins folder in the project
*   Open VRTrackingDemo

  

## Requirements for multiplayer mode

*   By clicking on the blueprint class logo, make sure that the world override is on **GameMode: Edit VRTrackingGame Mode**

  

![](https://t9012172487.p.clickup-attachments.com/t9012172487/e9f3eadd-cda0-4c5a-a661-4d12680a49e5/Screenshot%202024-09-06%20120501.png)

  

![](https://t9012172487.p.clickup-attachments.com/t9012172487/005bd21c-45b8-4717-938f-01d4a3b7259e/Screenshot%202024-09-06%20120404.png)

  

*   Check that PlayerStart doesn't show a BADsize logo, the current transform height is set at 114

![](https://t9012172487.p.clickup-attachments.com/t9012172487/29debbc5-521d-46c3-9536-8f7f40e84bd7/Screenshot%202024-09-06%20120854.png)

*   If you create a new scanned world mesh, make sure you **disable the collisions + add a plane as floor**
*   To use the CREWVRTracking Plugin, make sure in Playmode settings ( the three dots on the right of the viewport play buttons), that the **Net Mode** is set to **Play As Listen Server**. This will allow receiving data from the server, and so trackers and other headsets information.

  

![](https://t9012172487.p.clickup-attachments.com/t9012172487/a6fb7def-e5e8-441f-b737-b0e70ffa6f76/Screenshot%202024-09-06%20121258.png)

  

### Building the app and making a local shortcut of your .exe app to allow it launching to your computer and device

#### Connecting as a client

*   Platforms➝Windows➝Package project
*   Once your build is done, click right on the .exe app, and **create a shortcut (right click ➝ more options)**
*   Add "<serverIP>:17777" at the end of the target of the project shortcut

![](https://t9012172487.p.clickup-attachments.com/t9012172487/a2b9dbdf-4228-426f-8aac-55208c7d83a1/Screenshot%202024-09-06%20122158.png)

*   Open Vive business streaming on your headset
*   Play on the Viewport button in unreal
*   Open the shortcut .exe app

#### Launch a listen server from a package
to use the unreal editor for something else, while a project is playing

  

*   Platforms➝Windows➝Package project
*   Once your build is done, click right on the .exe app, and **create a shortcut**
*   Add "<LevelName>?listen?port=<PortNumber>"
*   Open Vive business streaming on your headset
*   Play on the Viewport button in unreal
*   Open the shortcut .exe app

#### Player Groups
(more details to come)

In UE, we can define different player groups that will have different behaviours.

For example, I have 3 immersants and I want them to trigger different objects. Then, in the shortcut, I'll put <group=1>, <group=2> and <group=3> to each shortcut.
# Vive Focus 3

# Map Making

November 2024 (this can change with Vive's updates..)

  

## Map making 101 with Vive Focus 3

  

### Map preparation

#### ArUco Markers

Make Aruco Markers with the [Vive Aruco app](https://forum.htc.com/topic/13535-app-marker-setting-generator-for-aruco-marker-update-on-2024716/#code=10h1E2IMWsk8Ve-Irb5fd-JfXkXvymUzsnsMykomExoUN-Qi8EKFwoKOaP1P0733mVFa9mFRV0IX403Tw3g3U-DhCKVN4THjlfmkxxb7MU-YMTPqG8JAHwbgjhhdIS2Z3rVNsrWTDpJVrD-p49d-Wr0YyXnA1OfURj-e8_9lL8Q=). Ideally, they should be as big as possible. If you print on A3, you can make them 28x28 centimeters.

  

Make them as « relocation based markers ». Drift correction should have precise distances between them, and it’s not ideal for fast map making.

  

#### Headset Preparation: offline or Normal mode?

  

Before making the map, check if the HMD is online (normal) or offline mode:

\- If it is offline, you want to import the map locally. It’s not ideal but can be useful if you don’t have access to the internet. But that means you’ll have to individually import the map to the headset without making a group, and that once they are back online they’ll synchronize with the map of their group.

\- Ideally, put them in normal mode (online) and make sure they connect to the Vive Buisiness+ Cloud (they should be connected to the internet) and that the one you are using to make the map is in a new group with no map assigned to it. That way, when the map is done, you can directly export it via Vive Business +. If your headset disconnected from the internet, you can always connect it through the vive manager phone app.

  
<img width="1429" alt="Capture d’écran 2024-12-05 à 11 01 53" src="https://github.com/user-attachments/assets/5bbfd1b6-f917-4b3e-96e1-b237cb9ffbee">

  
#### Vive Manager App (on the phone)

\- Make the map with your HMD, using the Vive Manager app on your phone. Pair your phone with the « golden headset », the HMD you want to use to create your map. If your HMD is connected to another phone, make sure you unpair the other phone via the settings in the headset.

Settings>Connectivity>Phone pairing

  
![IMG_4527](https://github.com/user-attachments/assets/faf19fa2-2151-4f9b-b894-6c90f4df2dcc)



\- On the app: Enterprise Features>LBE map configuration>Map Creation>Select Marker> import the Json file created earlier (the ids are always the same so it can always be the same one)>start

￼
![IMG_4523](https://github.com/user-attachments/assets/1c81d100-33b8-4188-8e44-f10fa9d27245)




### Map making

  

The map should be made with sections.

(nb: I noticed that after the first section, the % goes back to 0. What I do is I quickly hide the captors and click on next.)

For each section:

1- Make sure your cameras are clean

2- In the middle of the section, do 1 slow 360 turn with the HMD at shoulder level

3- Do 1 slow 360 turn with the HMD at knee level (better for trackers who have lower angles)

4- Do 1 slow 360 turn moving the headset up and down

5- Walk around the corners of the section

6- Repeat for each section

7- (you can hide the captors of the headset if you want to do each section on the app by clicking on « next »).

8- When you click on finish, lay the headset on the floor and wait for the saving of the map

  

#### After map creation, VR Space Setup

  
![IMG_4525](https://github.com/user-attachments/assets/928042c6-7a9e-43ed-a695-c221fba4acbe)



\- Chose your center (ideally in front of a marker)

\- Lay the HMD on the floor on a flat surface with the chosen direction, and do « Map center and direction », and « Calibrate floor » to 0.

\- You should do the previous steps two times because sometimes it doesn’t work (?).

￼- Export the map

<img width="1321" alt="Capture d’écran 2024-12-05 à 11 06 08" src="https://github.com/user-attachments/assets/dca7f128-0b9f-44de-928c-b6699fc74946">



Once the map is exported, you can check if you want with if the headsets reconnects with most of the markers and the environment. If it’s not the case in all of the space, use [Vive Environment scanner app](https://forum.htc.com/topic/16191-lbe-features-environment-scanner-20/) on the headset and check if every location has enough tracking points. (should be over 50 points).

#### Map refinement

￼
![IMG_4526](https://github.com/user-attachments/assets/6ac21739-c277-46aa-8416-d9c2516a9bd8)


If some parts don’t have enough points or if the environment/light changed too much, you can refine your app with the Vive manager app on your phone. Move a bit around the space so the headset has found back tracking (go near a sweet spot), soon after you’ll be able to scan the part of the space that was not tracking well.

  

Save your modification and export the refined map on Vive Buisness+

# Vive Ultimate Trackers

Things to install:



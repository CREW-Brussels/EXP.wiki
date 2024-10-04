https://github.com/CREW-Brussels/SPIN

## SPIN (SPatial Interface Network)

  

SPIN is an app that runs on a a Vive Focus 3 (it probably works on other Vive VR headsets) and acts as a bridge to use Vive Trackers such as [Vive Ultimate Trackers](https://www.vive.com/us/support/vive-xr/category_howto/installing-tracker-accessories.html) on other platforms.

SPIN uses Open Sound Control (OSC) to stream the trackers position and orientation on the network as well as battery status.

  

#### **Demo** **Video**

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/atiAZ8TPYQ0/0.jpg)](https://www.youtube.com/watch?v=atiAZ8TPYQ0)


### Installing

Download the latest version [here](https://github.com/CREW-Brussels/SPIN/releases) or build from source.

[Installing APK files on the headset](https://www.vive.com/us/support/focus3/category_howto/installing-apk-on-headset.html)

  

  

Alternative to install the app via Obtainium (2D app with entering the github link), to avoid installing the app back on every headset when there is an update.

  

*   Download Obtainium on your headset if the app is not on yet
*   Library ➝ 2D app (in the headset)
*   Open the github link in Obtainium ➝ [https://github.com/CREW-Brussels/SPIN](https://github.com/CREW-Brussels/SPIN)
*   Delete SPIN app if there is already one existing
*   Install latest version via git

### How to use SPIN

Spin is intended to be left unattended (the proximity sensor should be blocked or the data rate will be limited to 1Hz) all configuration must be done through a web browser on port 8081 (the IP address is displayed in the headset for convenience).

  

### Configuration Interface

Once the application is launched connect to the configuration interface at `http://<headset-ip-address>:8081/`

![](https://t9012172487.p.clickup-attachments.com/t9012172487/2bc6101d-c3f1-4bc5-9034-ffe824a4f061/362218853-93ad3850-878c-4ea1-9216-bdd9bbbb9786.png)

  

### Interface

The interface is organized in 4 sections:

#### Host

_Device Name_ is the name that will be used as the first part of the OSC address.

_Refresh Rate_ is the target frequency for the data packets.

#### Servers

OSC specification defines an application that receives OSC Packets as a "server".

This section allows addition, suppression and modification of "Servers", meaning network devices that will receive the OSC packets.

#### Roles

This section defines the data that will be sent. Changes can be made at runtime, for example to replace a low battery tracker with a fresh one with minimal interruption.

Each Role corresponds to one OSC address, may target one or more Servers and receives it's data from exactly one tracker.

_name_ is not used anywhere and only intended to identify the roles in the configuration interface.

_address_ is the last part of the OSC address.

_active_ when false the Role will remain in the configuration but will not be sending any data.

_servers_ is a list of target servers for this role.

_tracker_ is the data source for this role.

#### Trackers

This section allows monitoring of the trackers, it shows witch trackers are online, their tracking status and battery level.

  

## Example

#### General example

  

In this example we attach Tracker1 to a cart and Tracker0 to a door.

Tracker1's position and rotation will be sent to `broadcast` and `Another Server` as /SPIN/cart 50 times per seconds.

Tracker0's position and rotation will be sent to `broadcast` as /SPIN/door 50 times per seconds.

  

![](https://t9012172487.p.clickup-attachments.com/t9012172487/c51a644a-7f2d-455f-9d25-62198a80accc/362234077-9adb714a-c1ea-43a5-b45a-7d51ac31f6bf.png)

### Example using SPIN and Unreal Engine

Here (LINK COMING) is a set of blueprints, useful to make the link between the SPIN app and an Unreal project.

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/v=-wacF5J9cqQ&ab_channel=CREW.BRUSSELS/0.jpg)](https://www.youtube.com/watch?v=-wacF5J9cqQ&ab_channel=CREW.BRUSSELS)

  

#### OSCServer

The OSCServer Blueprint, when put in the scene, will allow you to receive the log information of the trackers, when the app is open in a headset. That way, you will be able to get the name of the tracker(s) you want to use, since their roles have been created earlier on the webpage of the app. This is possible, because SPIN is broadcasting.

  

#### OSCComponentTracker

The OSCComponentTracker Blueprint, when assigned to an actor, will allow you to use the position and orientation of the tracker(s), using its address.

![](https://t9012172487.p.clickup-attachments.com/t9012172487/3e4c2584-78f7-4085-859d-caa49d3fcf7a/OSCHierarchy.png)

In the address section, it should be entered like so: **/Server Name/address**

Embodied XR Performance framework: an open source framework for XR creation, with a focus on performative LBX. EXP embeds advanced features and tools developed by CREW into a standardised framework. The framework is centred around Unreal Engine 5.

Aside from code, we also publish workflows and guidelines about how we use XR.

## **1.** **CREW General Workflows**

### **1.1 Vive Focus Essentials**
#### 1.1.1 Vive Focus 3


#### 1.1.2 Vive Ultimate Tracker


### **1.2 Unreal Engine Essentials**


### **1.3 Xsens motion inertial capture**

### **1.4 Animation components**

#### 1.4.1 Auto-rigging
##### Sources
[Auto-Rigging Pro - Blender Market](https://blendermarket.com/products/auto-rig-pro?ref=247)

[Auto-Rigging Pro Documentation](https://www.lucky3d.fr/auto-rig-pro/doc/)

##### Rigging

The Blender add-on, after activation in Preferences, allows you to rig the character with Smart tool. First, you position dots on the body, then change skeleton settings to UE5, and press Go to generate a rig.

<img height="400" src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXfR46pTi3ikpYsXRh5kPyxuKmdfaAP2aNNIfCXwJxlEolj8mYj-qYeAt709m0uNqFevoagBsm8SNme75eggGYvM31aA_1NXyQuFdVUiJhk4Z1ifPS_ci2WO0JdmxjgtMKvVaI44UDyJGrwgX71iGP6OKqtw?key=GXZxDt3-NJ07AiOrja4ynw"/>

<img height="400" src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXfh2IxWtLch6XkD8i5vZHjH3U5WdsNrgN0Q5ynMoDecpBNpY7aka9rWQ0As_PzxaGR-tKg5lU2l5VtgGUYm_OPVCMr9Pjo1j712rzwDf82sraCGYN6N3zzfK0V9APHq9bl3z9EipCbnlCpKzN8eJn4sGDmL?key=GXZxDt3-NJ07AiOrja4ynw"/>

_Match to rig_ will generate an IK rig, which you then _bind_ to the body in the _Skin_ tab.

<img width="285" src="https://t9012172487.p.clickup-attachments.com/t9012172487/03debb7e-e1d1-48fa-ac3b-654dc49a956f/image.png"/>

The tool works best on typical humanoid characters but the thigh-hip is the weakest spot.

<img height="400" src="https://t9012172487.p.clickup-attachments.com/t9012172487/604c7fce-4ae6-4de4-bac1-9def2ca5c380/image.png"/><img height="400" src="https://t9012172487.p.clickup-attachments.com/t9012172487/eba38792-fe2a-439f-b4f6-b2aef197e4d3/image.png"/>

As well as knees:
<img height="400" src="https://t9012172487.p.clickup-attachments.com/t9012172487/9d3bed75-c783-438b-8634-da4151d5712d/image.png"/>

To correct the rig, use weight painting.

Recommendations:

1. Use a character in a T pose as a starting point.
2. Add a cube to the scene and scale down your character to the size of the cube. That’s a pretty accurate measurement of UE characters.

##### Export to UE5

1. **Make sure the character's size is correct. Use a cube as a reference and apply transforms to the mesh.**
2. Use the plugin “Export FBX” option to export it for UE5.
3. In UE5, use Mannequin third-person skeleton when importing.

#### 1.4.2 Facial animation with Motion Capture

### **1.5 Open Sound Control**


# Virtual Worlds Class Notes

---

## What is XR — eXtended Reality?

*From [https://www.interaction-design.org/literature/topics/extended-reality-xr](https://www.interaction-design.org/literature/topics/extended-reality-xr)*

Extended reality (XR) is an umbrella term for any technology that alters reality by adding digital elements to the *physical* or *real-world environment* to any extent and includes, but is not limited to, augmented reality (AR), mixed reality (MR) and virtual reality (VR).

Any new technology that blends the physical and virtual world will also be categorized as XR. The "X" in XR stands for any variable—any letter of the alphabet—that may be used in the future for such technologies.

![XR Diagram — Venn diagram showing AR, MR, and VR as overlapping circles inside the Extended Reality umbrella](images/xr-diagram.png)

*© Laia Tremosa and the Interaction Design Foundation*

---

## History of VR

*From [https://virtualspeech.com/blog/history-of-vr](https://virtualspeech.com/blog/history-of-vr)*

![Wheatstone stereoscope device — 1838 mirror-based stereoscope apparatus](images/wheatstone-stereoscope.png)

### 1838

Sir Charles Wheatstone was the first to describe [stereopsis](https://en.wikipedia.org/wiki/Stereopsis) in 1838 and was awarded the Royal Medal of the Royal Society in 1840 for his explanation of binocular vision, a research which led him to construct the stereoscope.

The research demonstrated that the brain combines two photographs (one eye viewing each) of the same object taken from different points to make the image appear to have a sense of depth and immersion (3-dimensional).

This technology enabled Wheatstone to create the earliest type of stereoscope. It used a pair of mirrors at 45 degree angles to the user's eyes, each reflecting a picture located off to the side.

### Stereoscopy

Stereoscopy (also called stereoscopics, or stereo imaging) is a technique for creating or enhancing the [illusion of depth](https://en.wikipedia.org/wiki/Depth_perception) in an image by means of [stereopsis](https://en.wikipedia.org/wiki/Stereopsis) for [binocular vision](https://en.wikipedia.org/wiki/Binocular_vision). The word stereoscopy derives from Greek στερεός (stereos) 'firm, solid', and σκοπέω (skopeō) 'to look, to see'. Any stereoscopic image is called a stereogram.

#### Early Stereoscopes

| Stereoscope Viewer | Stereo Photo Card |
|---|---|
| ![Early wooden stereoscope viewer with dual lenses](images/early-stereoscope.png) | ![Stereoscopic card showing Niagara suspension bridge interior](images/stereo-card.png) |

#### Viewmaster

| Viewmaster Device | Viewmaster Reel |
|---|---|
| ![Red Viewmaster toy device](images/viewmaster-device.png) | ![Viewmaster circular reel with images of Toronto](images/viewmaster-reel.png) |

![Early head-mounted display prototype — black and white photo of man wearing a bulky HMD device](images/early-hmd.png)

### 1968

Sutherland, with his student Bob Sproull, created the first virtual reality HMD, named [The Sword of Damocles](https://en.wikipedia.org/wiki/The_Sword_of_Damocles_(virtual_reality)). This head-mount connected to a computer rather than a camera and was quite primitive as it could only show simple virtual wire-frame shapes.

These 3D models changed perspective when the user moved their head due to the tracking system. It was never developed beyond a lab project because it was too heavy for users to comfortably wear; they had to be strapped in because it was suspended from the ceiling.

![Sword of Damocles VR system — early 1980s user wearing a large VR headset with data glove connected to computer equipment](images/sword-of-damocles.png)

### 1985

Jaron Lanier and Thomas Zimmerman founded VPL Research, Inc. This company is known as the first company to sell VR goggles and gloves. They developed a range of VR equipment, such as the DataGlove, EyePhone HMD and the Audio Sphere.

### 1995 — Nintendo Virtual Boy

| Virtual Boy Game Screen | Virtual Boy Console |
|---|---|
| ![Red monochrome Virtual Boy game screenshot showing tennis](images/virtual-boy-game.png) | ![Nintendo Virtual Boy console on stand with controller](images/virtual-boy-console.png) |

Nintendo launched the Virtual Boy console which played 3D monochrome video games. It was the first portable console to display 3D graphics. But it was a commercial failure due to:

- The lack of colour graphics
- The lack of software support
- It wasn't comfortable to use

### 1995 — QuickTime VR

QuickTime VR (also known as QTVR) is an image file format developed by [Apple Inc.](https://en.wikipedia.org/wiki/Apple_Inc.) for [QuickTime](https://en.wikipedia.org/wiki/QuickTime), and discontinued along with QuickTime 7. It allows the creation and viewing of [VR photography](https://en.wikipedia.org/wiki/VR_photography), photographically captured [panoramas](https://en.wikipedia.org/wiki/Panorama), and the viewing of objects photographed from multiple angles.

![QuickTime VR Authoring Studio box — Mac OS software package](images/quicktime-vr.png)

### 2007

Google introduced Street View. [Immersive Media](https://en.wikipedia.org/wiki/Immersive_Media) was identified as the contractor that captured the imagery for four of the five cities initially mapped by Street View, using its patented dodecahedral camera array on a moving car.

### 2010

Google introduced a stereoscopic 3D mode for Street View.

Palmer Luckey, an 18-year-old entrepreneur, created the first prototype of the Oculus Rift headset. It featured a 90-degree field of vision, which had never been seen before, and relied on a computer's processing power to deliver the images. This new development boosted and refreshed interest in VR.

### 2012

Luckey launched a Kickstarter campaign for the Oculus Rift which raised $2.4 million.

![Oculus Rift Kickstarter — "Step Into the Game" campaign page showing the headset with pre-order button](images/oculus-kickstarter.png)

### 2014

- Facebook bought the Oculus VR company for $2 billion.
- Sony announced that they were working on **Project Morpheus**, a VR headset for the PlayStation 4 (PS4).
- Google released the **Cardboard** — a low-cost and do-it-yourself stereoscopic viewer for smartphones.
- Samsung announced the **Samsung Gear VR**, a headset that uses a Samsung Galaxy smartphone as a viewer.

*From [https://www.intel.com/content/www/us/en/tech-tips-and-tricks/virtual-reality-vs-augmented-reality.html](https://www.intel.com/content/www/us/en/tech-tips-and-tricks/virtual-reality-vs-augmented-reality.html)*

---

## Hardware/Software Terminology

### Pass-Through

In VR, certain headsets allow you to access built-in cameras that give you access to view outside of your headset, allowing for mixed reality applications. Headsets may be capable of full color RGB or grayscale.

![Passthrough API on Oculus Quest 2 — grayscale view of a real-world desk with virtual objects overlaid](images/passthrough-api.png)

![Passthrough demo — man using Quest 2 headset with hands visible in passthrough mode](images/passthrough-demo.png)

### Frames per Second (FPS)

- Frequency at which a system can display consecutive images, or frames
- Without a high and constant frame rate (greater than 60 FPS), the motion won't look right, and you could even feel sick

### Field of View

- The angle of the observable world that can be seen
- If the window of view is too narrow, you could end up making unnatural head rotations

### Degrees of Freedom (DoF)

- The number of directions that an object can move or rotate. The six degrees of freedom are pitch, roll, yaw, left and right, forward and backward, up and down
- More DoFs allow you to move more naturally in VR

[Degrees of Freedom (DoF): 3-DoF vs 6-DoF (VR Example)](https://www.youtube.com/watch?v=jZr5KK7Z3bM&t=74s)

![3-DoF vs 6-DoF diagram — figure showing rotation-only (3DoF) vs full positional tracking (6DoF)](images/dof-diagram.png)

*From [https://virtualspeech.com/blog/degrees-of-freedom-vr](https://virtualspeech.com/blog/degrees-of-freedom-vr)*

### Latency

- The amount of time it takes a system to react/respond to movements or commands
- Latency is critical when it comes to the presence inside Virtual Reality — if the system doesn't respond instantly, it doesn't feel real

---

## Virtual Reality

VR is the most widely known of these technologies. It is fully immersive, which tricks your senses into thinking you're in a different environment or world apart from the real world. Using a head-mounted display (HMD) or headset, you'll experience a computer-generated world of imagery and sounds in which you can manipulate objects and move around using haptic controllers while tethered to a console or PC.

### Available Headsets

| Headset | Headset | Headset |
|---|---|---|
| **Meta Quest Pro 3** ![Meta Quest 3 white headset with controllers](images/meta-quest-3.png) | **Oculus Quest 2** ![Oculus Quest 2 white headset with controllers](images/oculus-quest-2.png) | **Meta Quest Pro** ![Meta Quest Pro dark headset with controllers](images/meta-quest-pro.png) |
| **Apple Vision Pro** ![Apple Vision Pro sleek dark headset front view](images/apple-vision-pro.png) | **Vive XR Elite** ![HTC Vive XR Elite headset with controllers](images/vive-xr-elite.png) | **Vive Focus 3** ![HTC Vive Focus 3 black standalone headset](images/vive-focus-3.png) |
| **Pico 4** ![Pico 4 white standalone headset with ring controllers](images/pico-4.png) | **Pico Neo 3** ![Pico Neo 3 white headset](images/pico-neo-3.png) | **Steam VR (HTC Vive)** ![HTC Vive headset with base stations and controllers](images/steam-vr.png) |

#### Legacy Headsets

| | | |
|---|---|---|
| Vive Pro ![HTC Vive Pro blue headset](images/vive-pro.png) | Vive Cosmos | Vive Focus |
| Oculus Quest | Oculus Rift S | Pico Neo 2 |
| Pico G2 4K | | |

---

## Mobile Augmented Reality

AR overlays digital information on real-world elements. Pokémon GO is among the best-known examples. Augmented reality keeps the real world central but enhances it with other digital details, layering new strata of perception, and supplementing your reality or environment.

| Apple iPad | Google Pixel 4a | Google Pixel 6 |
|---|---|---|

---

## Mixed Reality

MR brings together real world and digital elements. In mixed reality, you interact with and manipulate both physical and virtual items and environments, using next-generation sensing and imaging technologies. Mixed Reality allows you to see and immerse yourself in the world around you even as you interact with a virtual environment using your own hands—all without ever removing your headset. It provides the ability to have one foot (or hand) in the real world, and the other in an imaginary place, breaking down basic concepts between real and imaginary, offering an experience that can change the way you game and work today.

### Headsets

| | | |
|---|---|---|
| Magic Leap One | Nreal Air | Microsoft Hololens 2 |
| Tilt Five Augmented Reality System Kit | Meta Quest Pro 3 | Meta Quest Pro |
| Vive XR Elite | Pico 4 | Apple Vision Pro |

---

## XR Devices

| | | |
|---|---|---|
| Microsoft Azure Kinect | Emotiv | Intel Realsense Depth Camera |
| Leap Motion | Tobii Eye Tracker | Vive Trackers |
| Vive Wrist Trackers | Perception Neuron Body Trackers | |

---

## Assets Creation

### 3D Modeling Terms

| Term | Description |
|---|---|
| **Mesh** | 3D objects are composed of polygons. Vertices, Edges, and faces determine the shape of a 3D model |
| **Texture Mapping** | Refers to the process two-dimensional surface is placed around a 3D object to simulate certain material |
| **Rendering** | Refers to the process of adding texture maps, light sources, and other filters to create a final product |
| **Point Cloud** | A point cloud is a discrete set of data points in space. The points may represent a 3D shape or object. Each point position has its set of Cartesian coordinates (X, Y, Z). Point clouds are generally produced by 3D scanners or by photogrammetry software |

### [3D Sculpting/Modeling](https://i.materialise.com/blog/en/3d-modeling-terms/)

- **Polygon Modeling** – Vertices, Edges, and Faces
- **NURBS Modeling** – Uses Paths
- **Subdivisions Surfaces/NURMS Modeling** – subdivides polygonal faces to make smoother
- **Solid Modeling** – Used for generating parts used in rapid prototyping and manufacturing

#### Common 3D Modeling Software

**NURBS/NURMS**
- Autodesk Maya
- 3DS Max
- Blender
- Cinema 4D

**Sculpting**
- Mudbox
- ZBrush

**Parts Modeling**
- Rhino3D
- Solidworks
- Onshape

---

## 3D Scanning

### Photogrammetry

Photogrammetry is the process of taking multiple images of an object or space and using specialized software to recreate a digital 3D object or space.

*From [https://all3dp.com/1/best-photogrammetry-software/](https://all3dp.com/1/best-photogrammetry-software/)*

#### Software

- [RealityCapture](https://all3dp.com/1/best-photogrammetry-software/#realitycapture) and [Realityscan](https://www.unrealengine.com/en-US/realityscan)
- [Meshroom](https://all3dp.com/1/best-photogrammetry-software/#meshroom)
- [Autodesk ReCap](https://all3dp.com/1/best-photogrammetry-software/#autodesk-recap)
- [Agisoft Metashape](https://all3dp.com/1/best-photogrammetry-software/#agisoft-metashape)
- [Pix4Dmapper](https://all3dp.com/1/best-photogrammetry-software/#pix4dmapper)

### Hardware Scanners

These scanners use cameras to pick up the distance of pixels of Laser or Structured UV or Light patterns to generate a 3D object or space.

| Scanner Type | Model |
|---|---|
| **Structured Light** | Shining Einscan Pro 2x |
| **UV Structured Light** | Shining Einstar |
| **Laser (LIDAR)** | Leica RTC360, iPad Pro |

### Assets Resources

- [https://assetstore.unity.com/](https://assetstore.unity.com/)
- [https://sketchfab.com](https://sketchfab.com/)
- [https://www.turbosquid.com/](https://www.turbosquid.com/)
- [https://www.cgtrader.com/](https://www.cgtrader.com/)
- [https://stock.adobe.com](https://stock.adobe.com/)
- [http://www.sweethome3d.com/freeModels.jsp](http://www.sweethome3d.com/freeModels.jsp)
- [https://sketchfab.com/DigitalLife3D/models](https://sketchfab.com/DigitalLife3D/models)

### Digital Asset Files for Unity

- [.fbx](https://www.autodesk.com/products/fbx/overview)
- [.dae (Collada)](https://www.khronos.org/collada/)
- .dxf
- .obj

### AI Generated & NeRF

#### What is NeRF

*From [https://blogs.nvidia.com/blog/2022/03/25/instant-nerf-research-3d-ai/](https://blogs.nvidia.com/blog/2022/03/25/instant-nerf-research-3d-ai/)*

- **Luma AI** — [https://lumalabs.ai/](https://lumalabs.ai/)
- [Luma AI Imagine](https://captures.lumalabs.ai/imagine)
- [Luma Genie](https://lumalabs.ai/genie)
- [Meshy](https://app.meshy.ai/)
- [BlockadeSkybox AI labs skybox](https://skybox.blockadelabs.com/)
- [https://www.manyworlds.run/](https://www.manyworlds.run/)
- [Marble.ai](https://marble.worldlabs.ai/)
- [Move.ai](https://www.move.ai/)

---

## Getting Started with Unity

### Setting Up the Environment

#### Download and Install Unity Hub

- [https://store.unity.com/](https://store.unity.com/)
- Choose **Personal version** (free), Experienced Users, and download Unity Hub
- The Student version gives you access to more features

### Install a Version of Unity in Unity Hub

1. Open Unity Hub
2. Install **Unity 6.2 (6000.2.0f1)**

#### Add Modules

Modules are only necessary if you are building applications for a specific device. You can deselect installing Microsoft Visual Studio Community 2019 and Documentation.

### Download and Install [Visual Studio Code](https://code.visualstudio.com/)

### Creating a Unity Project

- Select your Unity Version
- Template ⟹ **Universal 3D**
- Unity Organization ⟹ Default Email
- Project Name
- Location *(Ensure that folder is not backed up in the cloud)*

### Unity Interface

| Panel | Description |
|---|---|
| **Project/Console Panel** | Manage assets and view debug output |
| **Hierarchy** | Lists all GameObjects in the scene |
| **Inspector** | View and edit properties of selected GameObject |
| **Scene/Game View** | Visual editor and runtime preview |

### Toolbar

| Tool | Description |
|---|---|
| **A. Hand Tool** | Pan through scene |
| **B. Move Tool** | Move Object XYZ Axis |
| **C. Rotate Tool** | Rotate Object XYZ Axis |
| **D. Scale Tool** | Scale Object XYZ Axis |
| **E. Rect Tool** | Adjust boundaries of Canvas Objects |
| **F. Move, Rotate, Scale Tool** | Combines tools |

### Scene, Camera, and Light

- It is very similar to a movie scene, which includes a camera and light.
- Press the play button in the toolbar to see the scene in the game view.

### What Happens in Play Mode

- When you press the play button you enable play mode.
- Unity allows you to make changes when you are in play mode.
- **The changes are temporary!**
- **Any changes you make while in Play Mode, will revert to the pre-Play Mode position, once you leave Play Mode.**

### Creating a New Scene

1. Click on the Scene folder
2. In the main project panel area, right click
3. Select **Scene**
4. Name your Scene
5. Press Enter
6. With your Scene file selected press Enter or Double click on your Scene file to open

---

## XR Setup

### Installing XR Interaction Toolkit

1. Open Package Manager
2. Delete Camera
3. Drag **Complete XR Origin Set Up Prefab** to Hierarchy
4. Open Project Settings
5. Add **XR Device Simulator**

---

## Working with 3D Objects and Assets

To create a 3D Object select **GameObject > 3D Object > Basic Primitive...**

| Cube | Sphere | Capsule | Cylinder | Plane | Quad |
|---|---|---|---|---|---|

### Placing the Cube

When you create a 3D object Unity will place it within the view.

1. Select the Cube in the hierarchy
2. In the inspector set the position **X: 0, Y: 0, Z: 0**

### Canvas vs 3D World View

One of the most confusing things about Unity is the relationship between the Canvas and your 3D world. When you place the cube at position 0,0,0, you are placing the cube at the 3D world origin point. This is also the bottom corner of the Canvas.

- **Origin Point: 0,0,0** = Bottom corner of the canvas
- **Y** = vertical axis
- **X** = horizontal axis
- **Z** = depth axis

### Moving, Rotating, and Scaling 3D Objects

#### Move Tool

Use the move tool to place items around your 3D world. Use your mouse to select the ends of the arrows and drag to move the cube.
- 🟢 **Green** = Y axis
- 🔴 **Red** = X axis
- 🔵 **Blue** = Z axis

#### Rotate Tool

Use the rotate tool to rotate objects. Place your cursor over the Red circle to rotate around the X axis, Green circle to rotate around the Y axis, or Blue circle to rotate around the Z axis.

#### Scale Tool

Use the scale tool to make objects larger or smaller. Use your mouse to select the ends cubes and drag to scale the cube. The middle cube scales the entire object.
- 🟢 **Green** = Y axis
- 🔴 **Red** = X axis
- 🔵 **Blue** = Z axis

### Going Beyond Primitives: Using Assets

Unity has a marketplace where you can purchase or download assets, tools, and other resources. **To download assets you will need a Unity account.**

[https://assetstore.unity.com](https://assetstore.unity.com/)

Try looking for:
- 3D
- Free Assets

#### Let's Download Some Assets

When you find an asset that you like click on the asset, then click on **Add to My Assets**.

[Food Pack 3D Microgames Add-Ons](https://assetstore.unity.com/packages/3d/food-pack-3d-microgames-add-ons-163295)

#### Unity Will Prompt You to Open in Unity or Go to My Assets Page

Click on **Open in Unity**

#### Make Sure to Login the Unity Software

Unity uses your account to keep track of assets that have been purchased or downloaded.

### Open Package Manager

When you click Open in Unity it will automatically open the Package Manager. You can also open it by clicking **Window > Package Manager**. Press **Download**, then **Import**.

> **If your package does not appear press the reset button**

#### Press or Select Which Items You Want to Import and Press the Import Button

#### Navigate Through Your Assets Folder to Find Your Models

#### 3D Model and Texture

A 3D model will contain various materials or textures to give it color and appearance. Expanding the arrow will show you all the materials, textures and base 3D model.

#### Click and Drag the Model into Your Scene

#### Download and Import the Low Poly Simple Nature Pack

[Low Poly Simple Nature Pack](https://assetstore.unity.com/packages/3d/environments/landscapes/low-poly-simple-nature-pack-162153)

#### Prefabs

A **Prefab** is a gameobject composed of multiple components. When downloading assets, some will come with a prefab folder. Click and drag those models to your scene.

Components can include:
- Animations
- Textures/Materials
- Scripts
- Colliders

---

## Adding UI Elements

### Designing an Interface in the Scene

#### Setting a Background

- Select the camera in the hierarchy
- In the inspector, select **Clear Flags**

### (Graphical) User Interface (GUI/UI)

- UI allows users to interact with the app
- UI elements: button, text (label), slider, progress bar, etc.
- **Canvas**: Canvas is the container for UI elements. Every single UI element must be included within a Canvas for it to be rendered within a scene. Unity will do it for you if you don't put a UI element in a Canvas.

### Create a XR UI Canvas in the Scene

The Canvas gameobject is a container that holds all user interface gameobjects.

*Unity menu → GameObject → UI → Canvas*

### Canvas > Canvas > Render Mode

The Render Mode determines how your canvas should look on the screen.

1. Select Canvas in the hierarchy
2. In the inspector, find the Canvas section

| Render Mode | Description |
|---|---|
| **Screen Space – Overlay** | Places UI elements on the screen rendered on top of the scene. If the screen is resized or changes resolution, the Canvas will automatically change size to match. |
| **Screen Space – Camera** | Similar to Screen Space - Overlay, but the Canvas is placed a given distance in front of a specified Camera. |
| **World Space** | The Canvas will behave as any other object in the scene. |

📖 [Canvas Documentation](https://docs.unity3d.com/2020.3/Documentation/Manual/UICanvas.html)

### Canvas > Canvas Scaler

| Mode | Description |
|---|---|
| **Constant Pixel Size** | Positions and sizes of UI elements are specified in pixels on the screen. |
| **Scale With Screen Size** | Positions and sizes can be specified according to the pixels of a specified reference resolution. |
| **Constant Physical Size** | Positions and sizes of UI elements are specified in physical units, such as millimeters, points, or picas. |

📖 [Canvas Scaler Documentation](https://docs.unity3d.com/2020.3/Documentation/Manual/script-CanvasScaler.html)

### Add a Text to Canvas

1. With Canvas selected in Hierarchy
2. Go to Unity Menu: **GameObject → UI → TextMeshPro**
3. In this way, Text will be a child object of Canvas, which means it is included on a Canvas (see their relation in Hierarchy)

📖 [TextMeshPro Tutorial](https://learn.unity.com/tutorial/working-with-textmesh-pro)

### Import TMP Essentials

### Center Anchor Point

Position is relative to the center of the canvas: **(X: 0, Y: 0)**

### Top Left Anchor Point

In this example, the New Text is going to be always 100px right by -100px down away from the top left.

![Anchor points diagram — showing center vs top-left anchor positioning in Unity canvas](images/anchor-points.png)

### TMP Text Object

![TMP Text Object inspector — Unity inspector panel showing TextMeshPro component settings](images/tmp-text-object.png)

---

## Changing the Skybox

#### Resources

- [Types of Mapping](https://en.wikipedia.org/wiki/360_video_projection)
- [https://www.manyworlds.run/](https://www.manyworlds.run/)
- [EML Panoramic Image](https://drive.google.com/file/d/1vGsZtHsb55SVRBipMPKzB6IZHmk47xK_/view?usp=share_link)

### Loading a Panoramic Image

1. Create a folder for your assets
2. [EML Example Image](https://drive.google.com/file/d/1vGsZtHsb55SVRBipMPKzB6IZHmk47xK_/view?usp=share_link)
3. In the folder, right click and import your panoramic image
4. Right click ⟹ Create ⟹ **Material**
5. In the shader box, select **Skybox**
6. Select **Cubemap**
7. Under Spherical, Select Texture, find and select texture
8. **Window ⟹ Rendering ⟹ Lighting**
9. Choose the **Environment Tab**, select **Skybox Material**, choose your material

### Creating a Unity Video Player Scene

*From [https://postproduction.emerson.edu/hc/en-us/articles/360021497813-360-Video-in-Unity](https://postproduction.emerson.edu/hc/en-us/articles/360021497813-360-Video-in-Unity)*

1. Import your 360° by selecting **Assets → Import New Asset...** from the menu bar and navigating to your video file.
2. Create a new **Render Texture** by selecting **Assets → Create → Render Texture** from the menu bar.
   - A render texture is a special type of texture that updates at runtime and serves as a destination for the video as it plays.
   - Rename the Render Texture (e.g., "360 Render Texture")
   - Select it and in the Inspector panel, change its resolution to match your video's resolution.
3. Create a new **Material** by selecting **Assets → Create → Material** from the menu bar.
   - Rename the Material (e.g., "360 Material")
   - Select the 360 Material and in the Inspector panel, select **"Skybox → Panoramic"** from the Shader property.
   - Drag the 360 Render Texture from the Project panel into the **"Spherical (HDR)"** property.
4. Select **Window → Rendering → Lighting Settings** from the menu bar.
   - Replace the "Default-Skybox" by dragging the 360 Material from the Project panel into the **"Skybox Material"** property.
5. Create a new Game Object by selecting **GameObject → Create Empty** from the menu bar.
   - Rename the newly created GameObject (e.g., "360 Game Object")
   - With the 360 Game Object selected, choose **Component → Video → Video Player** from the menu bar.
   - In the Inspector panel, drag the video footage into the **"Video Clip"** property and the 360 Render Texture into the **"Target Texture"** property.

---

## Adjusting Locomotion

### Adjusting Gravity

By default, the XR Interaction toolkit enables gravity for your XR Rig, thus making you fall when you start your experiences. You can remove gravity, allowing you to stay floating, or add a ground plane to make sure you do not fall into the abyss.

![Gravity settings — Unity inspector showing XR Rig locomotion gravity settings](images/gravity-settings.png)

### Setting Move Speed

![Move speed settings — Unity inspector showing movement speed configuration](images/move-speed.png)

---

## Understanding the Near-Far Interactor

The near-far interactor controls the interactions based on distance.

[How to Grab Objects in VR (Unity Near Far Interactor Tutorial)](https://www.youtube.com/watch?v=v_357e-OZbo)

### Ray Distance

![Ray distance diagram — Unity near-far interactor ray visualization](images/ray-distance.png)

### Important Near Far Interactor Settings

![Near Far Interactor settings — Unity inspector showing interactor configuration panel](images/near-far-settings.png)

#### Enables UI Interactions with the Controller

![UI interaction toggle — Unity inspector showing UI interaction enable setting](images/ui-interaction.png)

#### Enables if Objects Will Come Closer (near) or Stay in Their Relative Position (far)

| Far | Near |
|---|---|
| Object stays in place | Object moves toward user |

![Near vs Far interaction diagram](images/near-far-diagram.png)

#### Setting the Distance of the Casting Ray

![Ray cast distance settings — Unity inspector showing ray distance configuration](images/ray-cast-distance.png)

#### Setting the Type of Ray

| Cone Cast | Sphere Cast | Ray Cast |
|---|---|---|

### Hide Canvas Element with Button Click

Create a canvas (Start), panel, button (StartButton), and text (Project Information).

![Canvas hierarchy setup — Unity hierarchy showing canvas, panel, button structure](images/canvas-hierarchy.png)

To hide a canvas, in the onclick select the Start canvas.

![OnClick canvas selection — Unity inspector showing onClick event configuration](images/onclick-canvas.png)

Click **No Function ⟹ Canvas ⟹ bool enabled**

![bool enabled toggle — Unity inspector showing canvas enabled toggle via onClick](images/bool-enabled.png)

### Adding Gaussian Splats

---

## C# Scripts

### What Can a Script Do?

- Without programming, the designed interface or scene can only be static.
- With programming, you can:
  - Interact with user's input
  - Make the scene change, objects move and change their characteristics
  - Detect if something happens (e.g., if Mario jumps on top of a turtle) and design the result of that event (e.g., Mario gets more points)
  - And many more...

### Anatomy of Code

![Code anatomy diagram — diagram showing variables, functions, classes, and libraries nested hierarchy](images/code-anatomy.png)

*["De Brazza's Monkey"](https://www.flickr.com/photos/26811962@N05/14398780995) by [Steve Wilson](https://www.flickr.com/photos/26811962@N05) is licensed under [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/)*

| Concept | Definition |
|---|---|
| **Variables** | Symbolic representations of numbers, letters, or words |
| **Functions** | A modular block of code that can be called throughout your program. Functions use variables to add modularity. Contains: Variables |
| **Class** | A collection of functions and variables that are interdependent and work together. Contains: Functions, Variables |
| **Library** | A collection of classes that facilitate the implementation of specific tasks. Contains: Classes, Functions, Variables |

### Add a Text Box

Add a text box: **GameObject > UI > TMP Text**

![TMP Text creation — Unity menu showing UI TMP Text creation step](images/tmp-text-creation.png)

### Create a Script

1. Right-click in the Project panel, with the Assets folder selected, select **Create → Folder** and name it `Scripts`
2. Double-click Scripts folder, and right-click to **Create → C# Script**, and enter a name (e.g., `counter`)

### Attaching a C# Script

Create an empty game object: **GameObject > Create Empty**

![Empty GameObject — Unity hierarchy showing empty game object creation](images/empty-gameobject.png)

### Open Script

Make sure your file name matches the public class name.

### Data Types in C# (and Other Programming Languages)

![C# data types chart — table showing common C# data types with examples](images/data-types.png)

- Script Template — This is the default template for a Unity C# script
- A code block is surrounded by a pair of `{ }`
- A class needs its own block
- A function also needs its own block

| Scope | Description |
|---|---|
| Scope of the class/script | Outermost block |
| Scope of `Start()` | Runs once at initialization |
| Scope of `Update()` | Runs every frame |

![Unity C# script template — default MonoBehaviour template with Start and Update methods](images/script-template.png)

---

## Hide Canvas with Button Click with Script

1. Create a Canvas, Panel, Text (TMP), Button
2. Set the Render Mode ⟹ **World Space**
3. Set the X: -700, Y: 0, Z: -200, Width: 400, Height: 300
4. Additional Shader Channel: TexCoord1, Normal, Tangent
5. Rename gameobjects
6. Add Empty GameObject ⟹ Rename to `Script`
7. Create C# script ⟹ Name `openclosepanel`

### Script

```csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.UI;

public class openclosepanel : MonoBehaviour
{
    public Canvas moreinfo;
    public Button moreinfobutton;

    // Start is called before the first frame update
    void Start()
    {
        moreinfobutton.onClick.AddListener(()=>{
            moreinfo.enabled = false;
        });
    }

    // Update is called once per frame
    void Update()
    {       
    }
}
```

- Attach `moreinfo` (Canvas) and `closebutton` (Button)

---

## Open GameObject with XR Simple Interactable

1. Right click on moreinfo canvas gameobject, Create Empty Parent gameobject for moreinfo
2. Rename `Moreinfoopenclose`
3. Create a Cube: Position 0,150,200 — Scale 1,25,25
4. Create Text (TMP):
   - Position: 0,150,225
   - Width: 20
   - Height: 5
   - Rotation: 0,-90,0
   - Text: `open`
   - Font: 100
5. Rename cube ⟹ `moreinfoopencube` | Rename Text ⟹ `moreinfoopencubetext`
6. Deselect **Mesh Renderer** from cube and text
7. Add to Script `openclosepanel`:

```csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.UI;

public class openclosepanel : MonoBehaviour
{
    public Canvas moreinfo;
    public Button moreinfobutton;
    public GameObject mioopencube;
    public GameObject mioopentext;

    // Start is called before the first frame update
    void Start()
    {
        moreinfobutton.onClick.AddListener(()=>{
            moreinfo.enabled = false;
            mioopencube.GetComponent<Renderer>().enabled = true;
            mioopentext.GetComponent<Renderer>().enabled = true;
        });
    }

    // Update is called once per frame
    void Update()
    {       
    }
}
```

8. Add component to `moreinfoopencube` ⟹ **XR Simple Interactable**
9. Create Material
10. Add Hover Entered and Exited
11. Add Select Entered

---

## Making Trigger Activate without Grabbing/Selecting

Select the Ray Interactor on the Controller and find **Allow Hovered Activate** under Selection Configuration.

![Allow Hovered Activate — Unity inspector showing the Ray Interactor Allow Hovered Activate setting](images/allow-hovered-activate.png)

---

## Adding the Trigger to Grab/Select Action

Copy and paste the `triggerPressed` and the `trigger` into the **Select** and **Select Value** slots.

![Trigger to Select action — Unity inspector showing trigger input mapped to Select action](images/trigger-select-action.png)

### Creating New 360 Image Material

[Courtyard Image](https://drive.google.com/file/d/1WNSH0duKvhRSeICrvb3scO6U3dLLzQx_/view?usp=share_link)

![360 image material setup — Unity inspector showing skybox panoramic material configuration](images/360-material-setup.png)

#### Add Hover and Activate Actions

![Hover and Activate actions — Unity inspector showing XR interactable hover and activate event slots](images/hover-activate-actions.png)

#### Link Materials and Text Objects to Script Variables

![Script variable linking — Unity inspector showing material and text object linked to script fields](images/script-variable-link.png)

---

## Loading a New Scene

![Scene loading setup — Unity hierarchy showing scene transition setup](images/scene-loading.png)

![Scene build settings — Unity build settings window with scenes listed](images/build-settings.png)

### Create `nextscene.cs` Script — Attach to Cube

```csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.XR.Interaction.Toolkit;
using UnityEngine.SceneManagement;

public class nextscene : XRBaseInteractable
{
    public void changescene(){
        SceneManager.LoadScene("credits");
    }
}
```

#### Add Hover and Select Actions

On the select entered, link the nextscene object and add the `changescene` function.

![Select entered action — Unity inspector showing nextscene object linked to Select Entered event](images/select-entered.png)

#### Add Scene to Build Settings

![Add to build settings — Unity build settings window with Add Open Scenes button](images/add-to-build.png)

---

## Fix XR Origin Setup Bug for Multiple Scenes

1. Create a new script called `DontDestroyOnLoad`
2. Copy + paste this code into that script:

```csharp
void Start()
{
    DontDestroyOnLoad(this.gameObject);
}
```

3. In your first scene, drag the new script onto the **"Complete XR Origin Set Up"** gameobject.
4. In the rest of your scenes, turn off the **"Complete XR Origin Set Up"** gameobjects.

> Now, when you play, the same XR Origin will persist across each new scene and it seems like that fixed the issue of not being able to interact at the start of each additional scene.

---

## Coding Interactables

[Code Link](https://drive.google.com/file/d/1-AqfAI93t3tM3KpPy-BX7in17cerFqF-/view?usp=sharing)

```csharp
using UnityEngine;
using UnityEngine.XR.Interaction.Toolkit;
using UnityEngine.XR.Interaction.Toolkit.Interactables;

public class CodingInteractables : MonoBehaviour
{
    // Start is called once before the first execution of Update after the MonoBehaviour is created
    void Start()
    {
       XRSimpleInteractable backChange = GetComponent<XRSimpleInteractable>();
       // messagePrint.selectEntered.AddListener(PrintMessage);
       messagePrint.selectEntered.AddListener((SelectEnterEventArgs arg)=>{
           Debug.Log("Hello");
       });
    }

    // Update is called once per frame
    void Update()
    {         
    }

    void PrintMessage(SelectEnterEventArgs arg){
        Debug.Log("Hello");
    }
}
```

---

## Extending XRBaseInteractable

```csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.XR.Interaction.Toolkit;

public class extendingXRInteractable : XRBaseInteractable
{
    // Start is called before the first frame update
    void Start()
    {         
    }

    // Update is called once per frame
    void Update()
    {       
    }

    // https://docs.unity3d.com/Packages/com.unity.xr.interaction.toolkit@2.3/api/UnityEngine.XR.Interaction.Toolkit.XRInteractionUpdateOrder.UpdatePhase.html
    public override void ProcessInteractable(XRInteractionUpdateOrder.UpdatePhase updatePhase)
    {
        base.ProcessInteractable(updatePhase);
        if (updatePhase == XRInteractionUpdateOrder.UpdatePhase.Dynamic)
        {
            // Debug.Log("Is Hovered: " + isHovered);
            // Debug.Log("Is Selected: " + isSelected);
        }
    }     

    protected override void OnHoverEntered(HoverEnterEventArgs args)
    {
        base.OnHoverEntered(args);
        Debug.Log("Hover Entered");         
    }

    protected override void OnHoverExited(HoverExitEventArgs args)
    {
        base.OnHoverExited(args);
        Debug.Log("Hover Exited");         
    }

    protected override void OnSelectEntered(SelectEnterEventArgs args)
    {
        base.OnSelectEntered(args);
        Debug.Log("Select Entered");         
    }

    protected override void OnSelectExited(SelectExitEventArgs args)
    {
        base.OnSelectExited(args);
        Debug.Log("Select Exit");  
    }

    protected override void OnActivated(ActivateEventArgs args)
    {
        base.OnActivated(args);
        Debug.Log("Activated");         
    }

    protected override void OnDeactivated(DeactivateEventArgs args)
    {
        base.OnDeactivated(args);
        Debug.Log("Deactivated");  
    }
}
```

---

## Changing 360 Image

### Changing Backgrounds with XRSimpleInteractable Components

[Code Link](https://drive.google.com/file/d/1-ESVPChM_NqIlxxHcSEuQiwSMyBWwE9h/view?usp=sharing)

```csharp
using UnityEngine;
using UnityEngine.XR.Interaction.Toolkit;
using UnityEngine.XR.Interaction.Toolkit.Interactables;
using TMPro;

public class ChangeBackground : MonoBehaviour
{
    // Start is called once before the first execution of Update after the MonoBehaviour is created
    [SerializeField] Material waves;
    [SerializeField] Material courtyard;
    [SerializeField] TMP_Text backText;
    bool toogle = false;

    void Start()
    {
       XRSimpleInteractable backChange = GetComponent<XRSimpleInteractable>();
       // backChange.selectEntered.AddListener(PrintMessage);
       backChange.selectEntered.AddListener((SelectEnterEventArgs arg)=>{
           if(toogle == false){
               toogle = true;
               RenderSettings.skybox = courtyard;
               backText.text = "Return to the Beach";
           }else{
               toogle = false;
               RenderSettings.skybox = waves;
               backText.text = "Return to courtyard";
           }
       });
    }

    // Update is called once per frame
    void Update()
    {         
    }

    void PrintMessage(SelectEnterEventArgs arg){
        Debug.Log("Hello");
        RenderSettings.skybox = courtyard;
    }
}
```

### Create a New Script `nextimage.cs` with XRBaseInteractable

`Nextimage.cs` will be a `XRBaseInteractable` extended script. Attach to the nextimage sphere in the hierarchy. This script will use `OnSelectEntered` to swap out materials and change the text. A swap boolean variable keeps track of which image is loaded and swaps it whenever selected.

```csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.XR.Interaction.Toolkit;
using TMPro;

public class nextimage : XRBaseInteractable
{
    public Material eml;
    public Material courtyard;
    bool swap = false;
    public TMP_Text imageswaptext;     

    protected override void OnSelectEntered(SelectEnterEventArgs args)
    {
        base.OnSelectEntered(args);
        Debug.Log("Select Entered");
        if(swap == false){
            RenderSettings.skybox = courtyard;
            imageswaptext.text = "EML";
            swap = true;
        }else{
            RenderSettings.skybox = eml;
            imageswaptext.text = "Courtyard";
            swap = false;
        }         
    }
}
```

---

## XR Grab Interactable

![XR Grab Interactable — Unity inspector showing XR Grab Interactable component settings](images/xr-grab-interactable.png)

**Spider Man Mode** — Grab objects from a distance!

![Spider Man grab mode — demonstration of grabbing objects from far away using XR](images/spider-man-mode.png)

### Dynamic Attach Mode

![Dynamic Attach Mode comparison — side by side showing On vs Off grab behavior](images/dynamic-attach-mode.png)

| Dynamic Attach Mode Off | Dynamic Attach Mode On |
|---|---|
| Grabs always from center | Grabs from selection point |

---

## Digital Twin / Simulation

### What is a Digital Twin?

*[https://www.ibm.com/topics/what-is-a-digital-twin](https://www.ibm.com/topics/what-is-a-digital-twin)*

A digital twin is a virtual model designed to accurately reflect a physical object. The object being studied — for example, a wind turbine — is outfitted with various sensors related to vital areas of functionality.

### Digital Twins vs. Simulations

Although simulations and digital twins both utilize digital models to replicate a system's various processes, a digital twin is actually a virtual environment, which makes it considerably richer for study. The difference between digital twin and simulation is largely a matter of scale: While a simulation typically studies one particular process, a digital twin can itself run any number of useful simulations in order to study multiple processes. Simulations usually don't benefit from having real-time data.

#### Articles About Digital Twins

[Azure Digital Twins Overview](https://learn.microsoft.com/en-us/azure/digital-twins/overview)

![Azure Digital Twins — Microsoft Azure Digital Twins architecture diagram](images/azure-digital-twins.png)

#### Simulation/Digital Twin Experiences

- [The Last Goodbye](https://www.oculus.com/experiences/rift/1973329179388804/)
- [ViewNaija](https://www.oculus.com/experiences/rift/1768015683272466/)
- [VR Rome](https://store.steampowered.com/app/964460/VR_Rome/)
- [Roma VR – Domus](https://store.steampowered.com/app/1876680/Roma_VR__Domus/)

---

## Adding Gravity

![Gravity settings panel — Unity Rigidbody component showing gravity and mass settings](images/add-gravity.png)

![Physics material settings — Unity physics material configuration](images/physics-material.png)

![Gravity simulation — Unity scene showing object falling with gravity applied](images/gravity-simulation.png)

---

## Probuilder

Probuilder is a Unity package that allows you to create 3D models inside of Unity.

![Probuilder toolbar — Unity Probuilder tool panel with modeling tools](images/probuilder-toolbar.png)

![Probuilder mesh — Unity scene showing a Probuilder created 3D mesh](images/probuilder-mesh.png)

### Adding a 3D Model

![Adding 3D model with Probuilder — Unity workflow for adding geometry](images/probuilder-add-model.png)

### Apply a Material to Face

### Editing Textures

![Texture editing — Unity texture editor showing UV mapping interface](images/texture-editing.png)

### Understanding Unity Texture Mapping

- [Rendering Mode](https://docs.unity3d.com/2023.1/Documentation/Manual/StandardShaderMaterialParameterRenderingMode.html)
- [Albedo Color & Transparency](https://docs.unity3d.com/2023.1/Documentation/Manual/StandardShaderMaterialParameterAlbedoColor.html)
- [Specular Mode: Specular](https://docs.unity3d.com/2023.1/Documentation/Manual/StandardShaderMaterialParameterSpecular.html)
- [Metallic Mode: Metallic](https://docs.unity3d.com/2023.1/Documentation/Manual/StandardShaderMaterialParameterMetallic.html)
- [Smoothness](https://docs.unity3d.com/2023.1/Documentation/Manual/StandardShaderMaterialParameterSmoothness.html)
- [Normal Map (Bump Mapping)](https://docs.unity3d.com/2023.1/Documentation/Manual/StandardShaderMaterialParameterNormalMap.html)
- [Height Map (Parallax Mapping)](https://docs.unity3d.com/2023.1/Documentation/Manual/StandardShaderMaterialParameterHeightMap.html)
- [Occlusion Map](https://docs.unity3d.com/2023.1/Documentation/Manual/StandardShaderMaterialParameterOcclusionMap.html)
- [Emission](https://docs.unity3d.com/2023.1/Documentation/Manual/StandardShaderMaterialParameterEmission.html)
- [Detail Mask & Maps](https://docs.unity3d.com/2023.1/Documentation/Manual/StandardShaderMaterialParameterDetail.html)
- [The Fresnel Effect](https://docs.unity3d.com/2023.1/Documentation/Manual/StandardShaderFresnel.html)

[Quick Guide to 3D Textures](https://conceptartempire.com/texture-maps/)

TV Model and textures — [2018 Flat Screen TV on Sketchfab](https://sketchfab.com/3d-models/2018-flat-screen-tv-d885976821324ceb8fa4f1fa569b0295)

![TV texture mapping — Unity scene showing TV model with applied textures](images/tv-texture-mapping.png)

---

## Teleporting

![Teleportation Area setup — Unity scene showing teleportation area component on floor plane](images/teleportation-area.png)

- Add a **Teleportation Area** to Floor — this will allow you to teleport around the floor using the grab button. For **Teleportation Provider** select the XR Origin.

- [Streaming Image Sequence](https://github.com/unity3d-jp/StreamingImageSequence/blob/dev/Documentation~/FeaturePlayingSequentialImages.md)
- [Animating Sprites in Unity](https://mike-87852.medium.com/animating-sprites-in-unity-c0bab2ee1b5d)

![Sprite sheet — Unity sprite sheet showing sequential animation frames](images/sprite-sheet.png)

![Sprite editor — Unity sprite editor interface](images/sprite-editor.png)

[Introduction to Sprite Editor and Sheets](https://learn.unity.com/tutorial/introduction-to-sprite-editor-and-sheets#5ffbc6d4edbc2a0db6cc3186)

### Teleporting Through Code

```csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class Teleport : MonoBehaviour
{
    // Start is called before the first frame update
    [SerializeField] GameObject origin;
    [SerializeField] Transform home;
    [SerializeField] Animator anim;

    void Start()
    {       
    }

    // Update is called once per frame
    void Update()
    {       
    }

    void OnTriggerEnter(Collider collision){
        Debug.Log(collision.gameObject.name);
        if(collision.gameObject.name == "corner"){
            origin.gameObject.transform.position = home.position;
        }else if(collision.gameObject.name == "Sphere"){
            // StartCoroutine
            StartCoroutine("Teleporting", 5.0f);
        }
    }

    public void pokeTeleporting(){
        StartCoroutine("Teleporting", 3.0f);
    }

    IEnumerator Teleporting(float interval){
        // before
        anim.Play("countdown");
        yield return new WaitForSeconds(interval);
        origin.gameObject.transform.position = home.position;
        // after
    }
}
```

---

## Poking

![Poke interactor — Unity XR Poke Interactor component in inspector](images/poke-interactor.png)

![Poke collider setup — Unity collider configuration for poke interaction](images/poke-collider.png)

![Poke interaction demo — Unity scene showing poke interaction with a button](images/poke-demo.png)

![Poke settings — Unity inspector showing poke interactor settings](images/poke-settings.png)

![Poke visual feedback — Unity scene showing visual response to poke](images/poke-visual.png)

---

## Passthrough

[Meta OpenXR Passthrough Setup](https://docs.unity3d.com/Packages/com.unity.xr.meta-openxr@2.1/manual/get-started/scene-setup.html)

![Passthrough setup step 1 — Unity project settings showing Meta OpenXR passthrough configuration](images/passthrough-setup-1.png)

![Passthrough setup step 2 — Unity OpenXR features panel with passthrough enabled](images/passthrough-setup-2.png)

![Passthrough setup step 3 — Unity scene with passthrough camera background](images/passthrough-setup-3.png)

![Passthrough setup step 4 — Unity inspector showing AR Foundation components](images/passthrough-setup-4.png)

![Passthrough setup step 5 — Unity hierarchy with AR session and plane manager](images/passthrough-setup-5.png)

![Passthrough setup step 6 — Unity scene view showing passthrough enabled in editor](images/passthrough-setup-6.png)

### Spawn Cube from Controller

To the right controller add this script:

```csharp
using UnityEngine;
using UnityEngine.InputSystem;

public class SpawnCube : MonoBehaviour
{
    // Start is called once before the first execution of Update after the MonoBehaviour is created     
    public GameObject cubePrefab;
    public float spawnSpeed = 2.0f;
    public InputActionProperty inputAction;

    void Start()
    {         
    }

    // Update is called once per frame
    void Update()
    {
        if(inputAction.action.WasPressedThisFrame()){
            GameObject spawnedCube = Instantiate(cubePrefab, transform.position, transform.rotation);
            Rigidbody cubeRigidbody = spawnedCube.GetComponent<Rigidbody>();
            cubeRigidbody.linearVelocity = transform.forward * spawnSpeed;
        }
    }
}
```

![Spawn cube setup — Unity inspector showing SpawnCube script with prefab and input action assigned](images/spawn-cube-setup.png)

![Spawn cube result — Unity scene showing spawned cubes in front of controller](images/spawn-cube-result.png)

### Show Classification

![Show classification — Unity inspector showing ARPlane classification filter script](images/show-classification.png)

```csharp
using System.Collections.Generic;
using System.Collections;
using UnityEngine;
using UnityEngine.XR.ARFoundation;
using UnityEngine.XR.ARSubsystems;

public class ShowOnlyClassification : MonoBehaviour
{
    // Start is called once before the first execution of Update after the MonoBehaviour is created
    public ARPlaneManager planeManager;
    public PlaneClassifications classifications;

    private void OnEnable(){
        planeManager.planesChanged += SetupPlane;
    }

    private void SetupPlane(ARPlanesChangedEventArgs obj){
        List<ARPlane> newPlanes = obj.added;
        foreach(var item in newPlanes){
            if(item.classifications == classifications){
                //
            }else{
                Renderer itemRenderer = item.GetComponent<Renderer>();
                Destroy(itemRenderer);
            }
        }
    }    

    private void OnDisable(){
        planeManager.planesChanged -= SetupPlane;
    }
}
```

#### Good Tutorials

- [Tutorial 1](https://www.youtube.com/watch?v=nyFRuN1CYAI)
- [Tutorial 2](https://www.youtube.com/watch?v=AInCyUOfrds)
- [Tutorial 3](https://www.youtube.com/watch?v=QPUV3LmscWE)

---

## Building Your App

### Build Settings

#### Auto Graphics API — Deselect

![Auto Graphics API — Unity Player Settings showing Auto Graphics API unchecked](images/auto-graphics-api.png)

#### Android API Version

![Android API version — Unity Player Settings showing Minimum API Level](images/android-api-version.png)

#### Scripting Backend

![Scripting backend — Unity Player Settings showing IL2CPP scripting backend](images/scripting-backend.png)

#### Target Architecture

![Target architecture — Unity Player Settings showing ARM64 target architecture](images/target-architecture.png)

### Project Settings

![Project settings — Unity Project Settings overview panel](images/project-settings.png)

#### Update OpenXR

Open Packages folder, then `manifest.json`

![manifest.json — Unity Packages manifest.json file showing OpenXR package version](images/manifest-json.png)

### Tips

- If the headset does not connect, reset the USB debugging

---

## Github for Unity

[Github Desktop](https://desktop.github.com/download/)

![GitHub Desktop — GitHub Desktop application showing Unity project repository](images/github-desktop.png)

### Important Files

- `.gitignore` ⟹ Unity

![gitignore — Unity .gitignore file content](images/gitignore.png)

- [Download .gitattributes](https://drive.google.com/file/d/17-RdXD-7afmc4ZB0R3taPsyxdX10TayC/view?usp=drive_link)
- [Gitignore Alternate](https://drive.google.com/file/d/13BO5BnwaA17epSV3cZhnSyfUfdzCDzww/view?usp=sharing) — if you want to have more than one project in your github repository

### Other Resources

- [Oculus Setup for Mac](https://neerajjaiswal.com/how-to-setup-for-quest-2-development-on-mac-using-unity-without-bootcamp)
- [Oculus Developer Settings](https://developer.oculus.com/documentation/unity/unity-conf-settings/)
- [Oculus Integration](https://assetstore.unity.com/packages/tools/integration/oculus-integration-82022)
- [Ambient CG Textures](https://ambientcg.com/)

---

## Hand Tracking

### Packages to Install (Package Manager)

- **XR Plugin Management** — the foundation for configuring XR providers
- **XR Interaction Toolkit** (`com.unity.xr.interaction.toolkit`) — your main toolkit; also import the **Starter Assets** and **Hands Interaction Demo** samples from its Samples tab
- **XR Hands** (`com.unity.xr.hands`) — version 1.2.1 or newer (1.3.0 recommended); also import the **HandVisualizer** sample from its Samples tab
- **Shader Graph** — required for the materials used on the rendered hands

### Build Settings

Switch the platform to **Android** and select **ASTC** for texture compression.

### Project Settings → XR Plug-in Management

- Enable **OpenXR** as the plug-in provider on the Android tab.
- Under **OpenXR → OpenXR Feature Groups**, enable:
  - **Hand Tracking Subsystem**
  - **Meta Quest Support** *(only available in the Android tab)*
  - **Meta Hand Tracking Aim**
- Under **Interaction Profiles**, add:
  - **Oculus Touch Controller Profile** (for fallback controller support)
  - Optionally **Meta Quest Touch Pro Controller Profile**

### Project Settings → Player (Android)

- **Scripting Backend**: IL2CPP
- **Target Architecture**: ARM64 (required for Quest)
- **Minimum API Level**: Android 10 / API 29 (Quest 3 minimum)
- **Graphics API**: OpenGLES3 or Vulkan (Vulkan preferred for Quest 3)

### Graphics / URP

For Quest 3, the **Standalone Balanced Preset** and **Balanced URP Renderer Config** assets are a good baseline.

### Scene Setup

The XR Interaction Toolkit includes `XRInputModalityManager`, which automatically toggles between hand tracking interactors and controller interactors. The Hand Visualizer GameObject uses the `HandVisualizer` sample component from XR Hands to visually render the hands.

Use the **XR Origin (XR Rig)** prefab from XR Interaction Toolkit's Starter Assets, which already includes the hand tracking GameObjects. Delete the default Main Camera since the rig provides its own.

### Project Validation (Important!)

Navigate to **XR Plugin Management → Project Validation**. This tool will flag any missing or misconfigured settings. Run it and fix all errors.

### Quick Checklist Summary

| Setting | Value |
|---|---|
| Platform | Android |
| Texture Compression | ASTC |
| XR Plugin | OpenXR |
| Feature: Hand Tracking Subsystem | ✅ |
| Feature: Meta Quest Support | ✅ (Android tab only) |
| Feature: Meta Hand Tracking Aim | ✅ |
| Scripting Backend | IL2CPP |
| Architecture | ARM64 |
| URP Preset | Balanced (Quest 3) |

---

## Mud Foundation

### Mud Scripts

### How the Scripts Fit Together

The scripts are organized in three layers. The bottom layer defines reusable tools, the middle layer sets up your scene objects, and the top layer handles input.

**Foundation layer** (defines reusable tools):

| Script | Purpose |
|---|---|
| `MudGUI.js` | Defines `MudText` and `MudButton` (GUI elements) |
| `RaycastInteractorObject.js` | Defines `RayInteractor` (hover/click logic) |
| `XRRays.js` | Defines `makeRayLine` / `updateRayLine` (visible controller rays) |

**Scene setup layer** (uses the foundation):

| Script | Purpose |
|---|---|
| `GUIElements.js` | Creates the GUI objects (label, button, info panel) |
| `HelperFunctions.js` | Utility functions like `togglePanel` |
| `Interactables.js` | Creates the scene objects (cube, sphere) and stores them in Maps |

**Input layer** (uses scene setup):

| Script | Purpose |
|---|---|
| `MouseRaycast.js` | Wires mouse input to interactors (desktop/browser) |
| `XRRaycast.js` | Wires XR controller input to interactors (headset) |
| `XRRigMove.js` | Moves the player rig with the left thumbstick |

Scripts use `#pragma import` and `#pragma export` to share values across files.

---

### GUIElements.js

This script creates the GUI elements used throughout the scene and stores them in a `Map` so other scripts can look them up by name.

#### What it creates

| Name | Type | Description |
|---|---|---|
| `statusLabel` | MudText | A read-only text box |
| `actionButton` | MudButton | A clickable button |
| `infoPanel` | MudText | A hidden info panel (starts invisible) |

#### How to Access GUI Elements from Another Script

```javascript
#pragma import (GUIElements)  

// Get the button
const actionButton = GUIElements.get("actionButton");  

// Get the info panel
const infoPanel = GUIElements.get("infoPanel");  

// Show or hide the info panel
infoPanel.mesh.visible = true;  

// Change the text on the label
const statusLabel = GUIElements.get("statusLabel");
statusLabel.setText("New message here!");
```

#### MudText — Creating a Text Panel

MudText renders text onto a flat 3D plane.

```javascript
const label = MudText({
    sceneMesh:       cast(scene.getObjectByName("myLabel"), THREE.Mesh),
    text:            'Hello world',
    textColor:       '#ffffff',
    backgroundColor: '#111111',
    borderColor:     '#444444',
});
```

##### Options

| Option | Type | Default | Description |
|---|---|---|---|
| `sceneMesh` | THREE.Mesh | null | Scene mesh to borrow position and size from |
| `text` | string | `''` | Initial text to display |
| `textColor` | string | `'#ffffff'` | Text color as a CSS hex value |
| `backgroundColor` | string | `'#222222'` | Background fill color |
| `borderColor` | string | `'#555555'` | Border color |
| `fontSize` | number | 48 | Font size in canvas pixels |
| `resolution` | number | 512 | Canvas width in pixels (higher = sharper text) |

##### Methods

```javascript
label.setText("Updated text")   // change the displayed text
label.mesh.visible = false      // hide the panel
label.mesh.visible = true       // show the panel
```

#### MudButton — Creating a Clickable Button

```javascript
const btn = MudButton({
    sceneMesh:            cast(scene.getObjectByName("myButton"), THREE.Mesh),
    text:                 'Click Me',
    textColor:            '#ffffff',
    backgroundColor:      '#2255cc',
    hoverBackgroundColor: '#4477ff',
    borderColor:          '#99bbff',
    hoverBorderColor:     '#ffffff',
});

// Assign what happens when clicked
btn.onClick = (_hit) => {
    console.log("Button was clicked!");
};

// Must be called every frame inside update():
btn.update(raycast, isPressed, isReleased);
```

##### Methods

| Method | Description |
|---|---|
| `btn.setText("New Label")` | Change the button label |
| `btn.hover()` | Manually trigger the hover appearance |
| `btn.unhover()` | Revert to normal appearance |
| `btn.update(raycast, isPressed, isReleased)` | Must be called every frame |
| `btn.reset()` | Clear hover and press state |

---

### HelperFunctions.js

A small utility module.

#### togglePanel(panelObject)

Flips the visibility of any 3D object. If it is visible, it hides it. If it is hidden, it shows it.

```javascript
#pragma import (togglePanel)  

// Toggle a panel on or off
togglePanel(myPanel.mesh);  

// Works on any scene object, not just GUI panels
togglePanel(scene.getObjectByName("myObject"));
```

| Parameter | Type | Description |
|---|---|---|
| `panelObject` | THREE.Object3D | Any scene object (mesh, group, or GUI panel) |

---

### Interactables.js

Finds objects in the scene and organizes them into Maps so other scripts can look them up by name.

#### What it creates

**RaycastObjects** — objects that can be hovered and clicked:

| Key | Description |
|---|---|
| `RaycastObjects.get("cube")` | The cube mesh |
| `RaycastObjects.get("sphere")` | The sphere mesh |

**ToggleObjects** — UI panels that can be shown or hidden:

| Key | Description |
|---|---|
| `ToggleObjects.get("cubeText")` | Text panel for the cube |
| `ToggleObjects.get("sphereText")` | Text panel for the sphere |

> **Note:** Both text panels start hidden. `Interactables.js` calls `togglePanel()` on them when the scene loads.

#### How to Use the Maps from Another Script

```javascript
#pragma import (RaycastObjects, ToggleObjects)  

// Get the cube to attach an interactor to it
const cube = RaycastObjects.get("cube");  

// Show the text panel above the sphere
ToggleObjects.get("sphereText").visible = true;  

// Hide it again
ToggleObjects.get("sphereText").visible = false;
```

#### Adding Your Own Objects

```javascript
// Step 1: Place it in your scene editor

// Step 2: Register it in Interactables.js
const myBox = cast(scene.getObjectByName("myBox"), THREE.Object3D);
RaycastObjects.set("myBox", myBox);

// Step 3: Create an interactor in MouseRaycast.js or XRRaycast.js
```

---

### MouseRaycast.js

Connects mouse input to the interactable objects.

#### Lifecycle Functions

| Function | When it runs |
|---|---|
| `startup()` | Once when the scene loads |
| `update()` | Every frame |
| `dispose()` | When the scene is torn down (cleanup) |

#### RayInteractor — the Core Hover/Click Tool

```javascript
const interactor = new RayInteractor(targetObject);  

// Assign callbacks
interactor.onEnter = (_hit) => { /* ray just entered the object */ };
interactor.onHover = (_hit) => { /* ray is over the object, runs every frame */ };
interactor.onExit  = (_hit) => { /* ray just left the object */ };
interactor.onClick = (_hit) => { /* button pressed and released on the object */ };  

// Must be called every frame inside update():
interactor.update(raycast, isPressed, isReleased);
```

| Method | Description |
|---|---|
| `update(raycast, isPressed, isReleased)` | Must be called every frame |
| `reset()` | Clears hover and press state; fires onExit if needed |

#### How MouseRaycast.js Wires Everything Together

```javascript
// Step 1 — create an interactor for the cube
const cubeInteractor = new RayInteractor(RaycastObjects.get("cube"));  

// Step 2 — assign callbacks
cubeInteractor.onEnter = (_hit) => { domElement.style.cursor = 'pointer'; };
cubeInteractor.onExit  = (_hit) => { domElement.style.cursor = 'default'; };
cubeInteractor.onClick = (_hit) => { togglePanel(ToggleObjects.get("cubeText")); };  

// Step 3 — startup
function startup() {
    Input.mouse.start();
}  

// Step 4 — update
function update() {
    const mouseRaycast = Input.mouse.raycast(camera);
    const isPressed    = () => Input.mouse.isButtonPressed(MouseButton.Left);
    const isReleased   = () => Input.mouse.isButtonReleased(MouseButton.Left);  
    cubeInteractor.update(mouseRaycast, isPressed, isReleased);
}  

// Step 5 — dispose
function dispose() {
    Input.mouse.stop();
    cubeInteractor.reset();
}
```

#### Mouse Input API

| Call | Description |
|---|---|
| `Input.mouse.start()` | Begin capturing mouse events |
| `Input.mouse.stop()` | Stop capturing mouse events |
| `Input.mouse.raycast(camera)` | Returns a raycast from the current mouse position |
| `Input.mouse.isButtonPressed(MouseButton.Left)` | True while the left button is held down |
| `Input.mouse.isButtonReleased(MouseButton.Left)` | True the frame the left button is released |

---

### XRRaycast.js

The XR equivalent of MouseRaycast.js. Connects left and right XR controllers to the interactable objects.

#### Ray Line Helpers (from XRRays.js)

##### makeRayLine(color, length)

```javascript
const leftRay  = makeRayLine(0x0000FF);  // blue ray
const rightRay = makeRayLine(0xFF0000);  // red ray
```

| Parameter | Type | Default | Description |
|---|---|---|---|
| `color` | number | `0x0000ff` | Hex color (e.g. 0x0000FF for blue) |
| `length` | number | 15 | Length of the ray in world units |

Returns an object `{ line, length }` that you pass to `updateRayLine` every frame.

##### updateRayLine(rayLine, raycast)

```javascript
updateRayLine(leftRay, raycast);
```

#### XR Controller Input API

| Call | Description |
|---|---|
| `Input.xr.start()` | Begin listening for XR controller input |
| `Input.xr.stop()` | Stop listening |
| `Input.xr.count()` | Number of active controllers (0, 1, or 2) |
| `Input.xr.raycast(i)` | Raycast data for controller at index `i` |
| `Input.xr.handedness(i)` | Returns `'left'` or `'right'` for controller `i` |
| `Input.xr.axes(i)` | Thumbstick axes array for controller `i` |
| `Input.xr.isButtonPressed(i, 0)` | True while the trigger is held on controller `i` |
| `Input.xr.isButtonReleased(i, 0)` | True the frame the trigger is released on controller `i` |

> **Note:** Button index `0` is the trigger on most XR controllers.

#### How XRRaycast.js Wires Everything Together

```javascript
const leftInteractor  = new RayInteractor(RaycastObjects.get("cube"));
const rightInteractor = new RayInteractor(RaycastObjects.get("cube"));  

leftInteractor.onClick  = (_hit) => { togglePanel(ToggleObjects.get("cubeText")); };
rightInteractor.onClick = (_hit) => { togglePanel(ToggleObjects.get("cubeText")); };  

function startup() {
    Input.xr.start();
    leftRay  = makeRayLine(0x0000FF);
    rightRay = makeRayLine(0xFF0000);
}  

function update() {
    if (Input.xr.count() < 1) return;  // no controllers, skip  
    for (let i = 0; i < Input.xr.count(); i++) {
        const raycast = Input.xr.raycast(i);
        const hand    = Input.xr.handedness(i);  
        if (hand === 'left') {
            updateRayLine(leftRay, raycast);
            const lPressed  = () => Input.xr.isButtonPressed(i, 0);
            const lReleased = () => Input.xr.isButtonReleased(i, 0);
            leftInteractor.update(raycast, lPressed, lReleased);
        }
        if (hand === 'right') {
            updateRayLine(rightRay, raycast);
            const rPressed  = () => Input.xr.isButtonPressed(i, 0);
            const rReleased = () => Input.xr.isButtonReleased(i, 0);
            rightInteractor.update(raycast, rPressed, rReleased);
        }
    }
}  

function dispose() {
    Input.xr.stop();
    leftInteractor.reset();
    rightInteractor.reset();
    if (leftRay?.line)  scene?.remove(leftRay.line);
    if (rightRay?.line) scene?.remove(rightRay.line);
}
```

---

### XRRigMove.js

Moves the player through the scene using the left thumbstick. Movement stays flat (no flying).

#### How it works

```javascript
const MOVE_SPEED = 2.0;  // units per second  

function update(delta) {
    if (Input.xr.count() < 1) return;  
    for (let i = 0; i < Input.xr.count(); i++) {
        if (Input.xr.handedness(i) !== 'left') continue;  // left controller only  
        const axes    = Input.xr.axes(i);
        const strafe  = axes[2];  // thumbstick left/right
        const forward = axes[3];  // thumbstick up/down  
        // _move is built from strafe and forward, then rotated to match headset facing
        avatarRig.position.add(_move);
    }
}
```

#### Key Variables

| Variable | Description |
|---|---|
| `MOVE_SPEED` | How fast the player moves in units per second |
| `avatarRig` | The root XR rig — moving this moves the entire player |
| `avatarPOV` | The headset/camera — used to get the current facing direction |
| `delta` | Time in seconds since the last frame |

#### Thumbstick Axis Layout

| Axis index | Meaning |
|---|---|
| `axes[2]` | Left/right strafe. Positive = move right. |
| `axes[3]` | Forward/back. Positive = move backward. |

#### Customizing Movement Speed

```javascript
const MOVE_SPEED = 2.0;   // default speed
const MOVE_SPEED = 5.0;   // faster
const MOVE_SPEED = 1.0;   // slower
```

---

### Quick Reference — Common Patterns

#### Show or Hide a Panel When an Object is Clicked

```javascript
interactor.onClick = (_hit) => {
    togglePanel(ToggleObjects.get("cubeText"));
};
```

#### Change an Object's Color on Hover

```javascript
interactor.onEnter = (_hit) => { _hit.object.material.color.set(0xff6600); };
interactor.onExit  = (_hit) => { _hit.object.material.color.set(0xffffff); };
```

#### Update the Text on a Label

```javascript
const label = GUIElements.get("statusLabel");
label.setText("You clicked the cube!");
```

#### Add a Brand New Interactable Object (3 Steps)

```javascript
// Step 1 — Name the object in your scene editor, e.g. "myBox"

// Step 2 — Register it in Interactables.js:
const myBox = cast(scene.getObjectByName("myBox"), THREE.Object3D);
RaycastObjects.set("myBox", myBox);

// Step 3 — Create an interactor in MouseRaycast.js or XRRaycast.js:
const myBoxInteractor = new RayInteractor(RaycastObjects.get("myBox"));
myBoxInteractor.onClick = (_hit) => { console.log("myBox clicked!"); };
// Then call myBoxInteractor.update(...) inside update() every frame
// And call myBoxInteractor.reset() inside dispose()
```

---

## Linking Scenes

### Add a Link to Your Scene

This will allow you to connect between scenes when you paste a verse URL into the link URL area.

![Add scene link — Mud/verse interface showing link URL input field for scene connection](images/scene-link.png)

### Enable Tour Mode

This mode allows the host to transport all of the users to the different verses.

1. Publish your verse in production.

![Tour mode publish — verse publishing interface](images/tour-mode-publish.png)

2. Select Settings

![Tour mode settings — verse settings panel](images/tour-mode-settings.png)

![Tour mode options — verse tour mode toggle](images/tour-mode-options.png)

![Tour mode enable — verse tour mode enabled confirmation](images/tour-mode-enable.png)

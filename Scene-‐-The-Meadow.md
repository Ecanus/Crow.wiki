# Scope

This document lists the designs of all assets used in the scene _The Meadow_ for _Default to Us_' social media posts. This document is not a tutorial, and assumes basic competence in Blender.

The information in this page is aimed at the following audiences:

* Readers familiar with [Blender](https://www.blender.org/), or other 3D software.

* Readers familiar with Blender [modifiers](https://github.com/Ecanus/Crow/wiki/Glossary#modifiers).

* Readers familiar with [shaders](https://github.com/Ecanus/Crow/wiki/Glossary#shaders).

* Readers familiar with [Default to Us](https://github.com/Ecanus/Crow/wiki/Default-to-Us) social media posts.

## Table of contents

* [The Meadow](https://github.com/Ecanus/Crow/wiki/Scene-%E2%80%90-The-Meadow/#the-meadow)

* [Assets](https://github.com/Ecanus/Crow/wiki/Scene-%E2%80%90-The-Meadow#assets)

  * [Clouds](https://github.com/Ecanus/Crow/wiki/Scene-%E2%80%90-The-Meadow/#clouds)
  * [Fujifilm-based camera](https://github.com/Ecanus/Crow/wiki/Scene-%E2%80%90-The-Meadow/#fujifilm-based-camera)
  * [Grass](https://github.com/Ecanus/Crow/wiki/Scene-%E2%80%90-The-Meadow#grass)
  * [Picture portal](https://github.com/Ecanus/Crow/wiki/Scene-%E2%80%90-The-Meadow#picture-portal)
  * [Polaroid-based photos](https://github.com/Ecanus/Crow/wiki/Scene-%E2%80%90-The-Meadow#polaroid-based-photos)
  * [Rocks](https://github.com/Ecanus/Crow/wiki/Scene-%E2%80%90-The-Meadow#rocks)

# The Meadow

![Picture of The Meadow scene. Two large stones sit in the middle of a meadow. A camera and picture rest on the rocks.](https://github.com/Ecanus/Crow/blob/901e54bcef5f172f9516cc99626a374bbc34a54c/Images/Default_to_Us/Scene_The_Meadow/The_Meadow.png)
> The Meadow scene.

**_The Meadow_** is a scene used in animated 3D vignettes for _Default to Us'_ social media promotion. _The Meadow_ appears towards the end of animated vignettes as both a transitionary scene and establishing shot.

## Additional info

- [Starry Night Sky Tutorial by Kristof Dedene](https://www.youtube.com/watch?v=m4aOZm6auxQ&ab_channel=KristofDedene)

# Assets

An **asset** is an object, particle, or any other 2D/3D element in a Blender scene. 

_The Meadow_ contains 6 assets, listed as follows:

* Clouds
* Fujifilm-based camera
* Grass
* Picture portal
* Polaroid-based photos
* Rocks

## Clouds

![The Clouds assets. They use planes as their base and shaders to emulate cloud effects.](https://github.com/Ecanus/Crow/blob/6c94f83834a489d1359ca2286da3c168e9e864ec/Images/Default_to_Us/Scene_The_Meadow/Clouds.png)
> The Clouds.

The **Clouds** asset uses [planes](https://github.com/Ecanus/Crow/wiki/Glossary#plane) and [shader](https://github.com/Ecanus/Crow/wiki/Glossary#shaders) nodes to render and simulate cumulus cloud effects. This asset has no modifier and contains one material.

The shader for the Clouds asset includes the following shader nodes:

* Noise texture
* Voronoi texture
* Gradient texture

The Clouds asset uses [keyframes](https://github.com/Ecanus/Crow/wiki/Glossary#keyframe) on the rotation of the X and Y coordinates of Voronoi textures to simulate movement.

### Additional info

* [Clouds Tutorial by Kristof Dedene](https://www.youtube.com/watch?v=ZwhK51dSSbk&ab_channel=KristofDedene)

## Fujifilm-based camera

![The completed Fujifilm-based camera asset, based on a Fujifilm X100V camera.](https://github.com/Ecanus/Crow/blob/6b7fc646ee90ff461139fc123496dacb1cf9f511/Images/Default_to_Us/Scene_The_Meadow/Fujifilm_Based_Camera.png)
> The completed Fujifilm-based camera.

The **Fujifilm-based camera** asset is a low-poly rendition of a compact camera. It is based on older versions of the [Fujifilm X100V](https://fujifilm-x.com/en-ca/products/cameras/x100v/), and contains multiple sub-elements, listed as follows:

* Context buttons
* Exposure compensation dial
* Exposure compensation dial notch
* FN button
* Hot shoe
* Indicator lamp
* LCD monitor
* Lens
* Main body
* Selector buttons
* Shutter button
* Shutter speed dial
* Strap eyelets
* Viewfinder selector


### Additional info

* [Parts of a Fujifilm X100T](https://fujifilm-dsc.com/en/manual/x100t/parts/parts_camera/index.html)

---

### Context buttons

![The Context buttons asset located on the back face of the camera asset.](https://github.com/Ecanus/Crow/blob/6c94f83834a489d1359ca2286da3c168e9e864ec/Images/Default_to_Us/Scene_The_Meadow/Context_Buttons.png)
> The Context Buttons, highlighted in orange.

The **Context buttons** asset is a small panel on the back face of the camera. It uses a cube primitive as its base, has no modifiers, and contains one material.

### Exposure compensation dial

![The Exposure compensation dial and its knurling on the top right part of the camera.](https://github.com/Ecanus/Crow/blob/6c94f83834a489d1359ca2286da3c168e9e864ec/Images/Default_to_Us/Scene_The_Meadow/Exposure_Compensation_Dial.png)
> The Exposure compensation dial, highlighted in orange. With the Exposure compensation dial knurling around it.

The **Exposure compensation dial** asset is a wheel-like element on the top right part of the camera. It uses a cylinder primitive as its base. It has no modifiers and contains one material.

The Exposure compensation dial contains a sub-element called the Exposure compensation dial knurling. The [knurling](https://en.wikipedia.org/wiki/Knurling) sits along the outermost rim of the Exposure compensation dial. 

#### Exposure compensation dial knurling

![The Exposure compensation dial knurling around the corresponding dial.](https://github.com/Ecanus/Crow/blob/3084d5ac76b6e6939e2adc4bca339dcf67461138/Images/Default_to_Us/Scene_The_Meadow/Exposure_Compensation_Dial_Knurling.png)
> The Exposure compensation dial knurling, highlighted in orange.

The **Exposure compensation dial knurling** is made from a cube primitive. The cube is reshaped into a four-sided pyramid, with its base placed against the outermost rim of the Exposure compensation dial. The Exposure compensation dial knurling contains one material.

The Exposure compensation dial knurling combines two [Array modifiers](https://github.com/Ecanus/Crow/wiki/Glossary#array-modifier) to create several copies of the four-sided pyramids around the dial.

### Exposure compensation dial notch

![The Exposure compensation dial notch on the top right of the camera.](https://github.com/Ecanus/Crow/blob/6c94f83834a489d1359ca2286da3c168e9e864ec/Images/Default_to_Us/Scene_The_Meadow/Exposure_Compensation_Dial_Notch.png)
> The Exposure compensation dial notch, highlighted in orange.

The **Exposure compensation dial notch** asset is a small, box-shaped element adjacent to the Exposure compensation dial. It uses a cube primitive as its base. It has no modifiers and contains two materials:

* One material for the outer surface.
* One material for the inner section of the notch.

### FN button

![The FN button on the top right part of the camera.](https://github.com/Ecanus/Crow/blob/6c94f83834a489d1359ca2286da3c168e9e864ec/Images/Default_to_Us/Scene_The_Meadow/FN_Button.png)
> The FN button, highlighted in orange.

The **FN button** asset is a cylindrical button on the top right of the camera. It uses a cylinder primitive as its base. It has no modifiers and contains one material.

### Hot shoe

![The Hot shoe of the camera, located on the top middle part of the asset.](https://github.com/Ecanus/Crow/blob/6c94f83834a489d1359ca2286da3c168e9e864ec/Images/Default_to_Us/Scene_The_Meadow/Hot_Shoe.png)
> The camera Hot shoe, highlighted in dark and light orange.

The **Hot shoe** asset is a box-shaped slot on top of the camera. It uses a cube primitive as its base. It has a [Solidify modifier](https://github.com/Ecanus/Crow/wiki/Glossary#solidify-modifier) and contains one material.

The Hot Shoe consists of two sub-elements:

* Hot shoe rings
* Hot shoe inner

The **Hot shoe rings** are four separate circular detailings. Each of the four circular detailings is made from a cylinder primitive. This asset uses no modifiers and contains one material.

The **Hot shoe inner** is an elongated semi-circle shaped object. The Hot shoe inner uses a cube primitive as its base. It has no modifiers and contains one material.

### Indicator lamp

![The indicator lamp on the back face of the camera asset. It sits on the right side of the camera.](https://github.com/Ecanus/Crow/blob/6c94f83834a489d1359ca2286da3c168e9e864ec/Images/Default_to_Us/Scene_The_Meadow/Indicator_Lamp.png)
> The Indicator lamp, highlighted in orange.

The **Indicator lamp** asset is a small, circular element on the back face of the camera. It uses a cylinder primitive as its base. It has no modifiers and contains one material.

### LCD monitor

![The LCD Monitor on the back face of the camera asset. It sits in the center of the camera.](https://github.com/Ecanus/Crow/blob/6c94f83834a489d1359ca2286da3c168e9e864ec/Images/Default_to_Us/Scene_The_Meadow/LCD_Monitor.png)
> The LCD monitor, highlighted in orange.

The **LCD monitor** asset is a large, rectangular element on the back face of the camera. It is made from a cube primitive. It uses no modifiers and contains two materials:

* One material for the monitor's outer border.
* One material for the monitor's screen.

### Lens

![The lens for the camera asset, on the front of the camera.](https://github.com/Ecanus/Crow/blob/6c94f83834a489d1359ca2286da3c168e9e864ec/Images/Default_to_Us/Scene_The_Meadow/Lens.png)
> The camera lens, highlighted in orange.

The **Lens** asset is a cylindrical extrusion on the front face of the camera. It uses a cylinder primitive as its base. The Lens asset has no modifiers and contains three materials:

* One material for the lens body.
* One material for the lens glass.
* One material for the inner lens elements.

The Lens contains two further sub-elements:

* The Aperture ring knurling
* The Focus ring knurling

![The knurling for both the Aperture ring and the Focus ring.](https://github.com/Ecanus/Crow/blob/28fe39abc44b343e8c58eb141da84b55250a9f35/Images/Default_to_Us/Scene_The_Meadow/Lens_Knurling.png)
> The Focus ring knurling highlighted in light orange. Both the Aperture ring knurling highlighted in dark orange.

Both the **Aperture ring knurling** and **Focus ring knurling** assets are elongated box-like elements. The Aperture ring knurling is situated on the handles of the camera's aperture ring. The Focus ring knurling is situated along the rim of the camera's focus ring.

The two knurling assets use a cube-primitive as a base, and both contain one material. Both the Aperture ring knurling asset and the Focus ring knurling asset use an [Array modifier](https://github.com/Ecanus/Crow/wiki/Glossary#array-modifier) to create several copies of an elongated cube on the surface of the aperture ring handles and the focus ring rim, respectively.

### Main body

![The main body asset. It is the base of the entire Fujifilm-based camera.](https://github.com/Ecanus/Crow/blob/6c94f83834a489d1359ca2286da3c168e9e864ec/Images/Default_to_Us/Scene_The_Meadow/Main_Body.png)
> The Main body of the camera, highlighted in orange.

The **Main body** asset is the largest sub-element of the Fujifilm-based camera. It is a box-like object made from a cube primitive. It uses no modifiers and contains six materials:

* One material for the darker mid-section.
* One material for the lighter outer sections.
* One material for the viewfinder window.
* One material for the darker lenses.
* One material for the clear lenses.
* One material for the dark dials.

### Selector buttons

![The Selector buttons asset on the back face of the camera. It sits in the bottom right corner.](https://github.com/Ecanus/Crow/blob/6c94f83834a489d1359ca2286da3c168e9e864ec/Images/Default_to_Us/Scene_The_Meadow/Selector_Buttons.png)
> The Selector buttons, highlighted in orange.

The **Selector buttons** asset is a group of four circular elements. The Selector buttons are on the back face of the camera. Each element uses a cylinder primitive as its base. The Selector buttons asset has no modifier and contains one material.

### Shutter button

![The Shutter button asset on the top right corner of the camera. The button sits towards the front of the button layout.](https://github.com/Ecanus/Crow/blob/6c94f83834a489d1359ca2286da3c168e9e864ec/Images/Default_to_Us/Scene_The_Meadow/Shutter_Button.png)
> The Shutter button, highlighted in orange.

The **Shutter button** asset is a cylindrical button on the top right of the camera. It uses a cylinder primitive as its base. It has no modifier and contains one material.

### Shutter speed dial

![The Shutter speed dial on the top right corner of the camera. The dial is the largest asset on the top right corner of the camera.](https://github.com/Ecanus/Crow/blob/6c94f83834a489d1359ca2286da3c168e9e864ec/Images/Default_to_Us/Scene_The_Meadow/Shutter_Speed_Dial.png)
> The Shutter speed dial, highlighted in orange.

The **Shutter speed dial** asset is a cylindrical wheel on the top right part of the camera. It uses a cylinder primitive as its base. The Shutter speed dial has no modifiers and contains one material.

The Shutter speed dial contains a sub-element called the **Shutter speed dial knurling**. The [knurling](https://en.wikipedia.org/wiki/Knurling) is situated along the outermost rim of the Shutter Speed Dial. 

#### Shutter speed dial knurling

![The Shutter speed dial knurling around the Shutter speed dial.](https://github.com/Ecanus/Crow/blob/ade6890f8a3de0e2121c2298e2f73987862899c6/Images/Default_to_Us/Scene_The_Meadow/Shutter_Speed_Dial_Knurling.png)
> The Shutter speed dial knurling, highlighted in orange.

The Shutter speed dial knurling is made from a cube primitive. The cube is reshaped into a four-sided pyramid, with its base placed against the outermost rim of the Shutter speed dial. The Shutter speed dial knurling combines two [Array modifiers](https://github.com/Ecanus/Crow/wiki/Glossary#array-modifier) to create several copies of the four-sided pyramids around the Shutter speed dial. The Shutter Speed Dial Knurling contains one material.

### Strap eyelets

![Two strap eyelets sit on either side of the camera, on the top half of the camera.](https://github.com/Ecanus/Crow/blob/6c94f83834a489d1359ca2286da3c168e9e864ec/Images/Default_to_Us/Scene_The_Meadow/Strap_Eyelet.png)
> The camera Strap eyelets, highlighted in dark orange and light orange.

The **Strap eyelet** asset is a ring-like projection on either side of the camera. There are two Strap eyelet assets in the Fujifilm-based camera. Neither Strap eyelet uses a modifier. Both Strap Eyelet assets contain one material.

### Viewfinder selector

![The Viewfinder selector asset sits on the front face of the camera, near the top of the camera.](https://github.com/Ecanus/Crow/blob/6c94f83834a489d1359ca2286da3c168e9e864ec/Images/Default_to_Us/Scene_The_Meadow/Viewfinder_Selector.png)
> The Viewfinder selector, highlighted in orange.

The **Viewfinder selector** asset is a circular element with an upper extrusion. The Viewfinder selector sits on the front face of the camera. It uses no modifiers and contains three materials:

* One material for the main element.
* One material for the inner circular face.
* One material for the indent of the upper extrusion.

## Grass

![The Grass for the scene. Uses a plane as its base and a particle system to render the blades of grass.](https://github.com/Ecanus/Crow/blob/6c94f83834a489d1359ca2286da3c168e9e864ec/Images/Default_to_Us/Scene_The_Meadow/Grass.png)
> The Grass.

The **Grass** asset uses a [plane](https://github.com/Ecanus/Crow/wiki/Glossary#plane) with a [particle](https://github.com/Ecanus/Crow/wiki/Glossary#particles) system to simulate grass. The Grass asset contains a particle system modifier, and one material.

The material for the Grass asset has two separate color ramps to simulate grass blown in the wind. The shader nodes of the Grass asset are animated are as follows:

* _Noise texture shader node:_ [keyframes](https://github.com/Ecanus/Crow/wiki/Glossary#keyframe) on the X and Y coordinates of the location attribute, to replicate shadows on the grass.
* _Wave texture shader node:_ keyframes on the X coordinates of the location attribute, to replicate waves of wind against the grass.

A **Turbulence** object sways the blades of the Grass asset in random directions. Keyframes on the Y coordinate of the Turbulence object's rotation moves the object throughout the animated vignette.

A **Wind** object sways the blades of the Grass asset in a specified direction.

### Additional info

* [Procedural Grass by TadayoshiCG](https://www.youtube.com/watch?v=n93w5DfUzpo&ab_channel=TadayoshiCG)

## Picture portal

![The Picture portal asset is the focal-point of The Meadow scene.](https://github.com/Ecanus/Crow/blob/6c94f83834a489d1359ca2286da3c168e9e864ec/Images/Default_to_Us/Scene_The_Meadow/Picture_Portal.png)
> The Picture portal. The inner material is the Portal_Mask material.

The **Picture portal** is a flat, low-poly asset. It resembles a Polaroid photograph. The Picture portal asset is made from a plane, uses no modifiers and contains two materials:

* A material for the white border.
* A material for the portal (called, **Portal_Mask**)

The Portal_Mask material uses a cryptomatte node to render a Blender scene on top of itself. 

**Cryptomatte** is an open-source software that can create image masks in a scene.

### Additional info

* [How to Make Portals by BlenderKid](https://www.youtube.com/watch?v=S8DoEQ83dXQ&ab_channel=BlenderKid)
* [Cryptomatte GitHub](https://github.com/Psyop/Cryptomatte)

## Polaroid-based photos

![The Polaroid-based photo. Multiple copies of this asset are used in The Meadow scene.](https://github.com/Ecanus/Crow/blob/6c94f83834a489d1359ca2286da3c168e9e864ec/Images/Default_to_Us/Scene_The_Meadow/Polaroid_Based_Photo.png)
> The Polaroid-based photos.

The **Polaroid-based photos** assets are flat, low-poly assets. These assets resemble Polaroid photographs. They use planes as their base,  have an [Array modifier](https://github.com/Ecanus/Crow/wiki/Glossary#array-modifier) and contain two materials:

* A material for the white border.
* A material for the inner, blue square.

The Meadow scene contains a stack of Polaroid-based photos beside the Fujifilm-based camera.

## Rocks

![The two Rock assets. The large one gives a base. The smaller one adds asymmetry to the composition.](https://github.com/Ecanus/Crow/blob/6c94f83834a489d1359ca2286da3c168e9e864ec/Images/Default_to_Us/Scene_The_Meadow/Rocks.png)
> The Rocks.

The **Rocks** assets are large, chunky objects. They use subdivided cube primitives as their base. They have a [Subdivision modifier](https://github.com/Ecanus/Crow/wiki/Glossary#subdivision-modifier) and contain one material.

### Additional info

* [Stylized Toon Shaders by Kevandram](https://www.youtube.com/watch?v=vRALvQSS1vw&t=99s&ab_channel=Kevandram)


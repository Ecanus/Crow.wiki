# Scope

This document covers the design and development of all assets used in the scene _The Meadow_ for _Default to Us_' social media posts. This document is not a tutorial, and assumes basic competence in Blender.

This document is aimed at the following audiences:

* Readers familiar with [Blender](https://www.blender.org/), or other 3D software.

* Readers familiar with Blender [modifiers](https://github.com/Ecanus/Crow/wiki/Glossary#modifiers).

* Readers familiar with [shaders](https://github.com/Ecanus/Crow/wiki/Glossary#shaders).

* Readers familiar with [Default to Us](https://github.com/Ecanus/Crow/wiki/Default-to-Us) social media posts.

## Table of contents

* [The Meadow](https://github.com/Ecanus/Crow/wiki/Scene-%E2%80%90-The-Meadow/#the-meadow)

* [Assets](https://github.com/Ecanus/Crow/wiki/Scene-%E2%80%90-The-Meadow#assets)

  * [Fujifilm-based camera](https://github.com/Ecanus/Crow/wiki/Scene-%E2%80%90-The-Meadow/#fujifilm-based-camera)

  * [Clouds](https://github.com/Ecanus/Crow/wiki/Scene-%E2%80%90-The-Meadow/#clouds)

# The Meadow

> Caption: Picture of The Meadow.

**_The Meadow_** is a scene in animated 3D vignettes for _Default to Us'_ social media promotion. _The Meadow_ appears in all animated vignettes as the transitionary scene that houses the picture portal.

The scene skybox uses a gradient Color Ramp to blend between white and blue.

## Additional info

- [Starry Night Sky Tutorial by Kristof Dedene](https://www.youtube.com/watch?v=m4aOZm6auxQ&ab_channel=KristofDedene)

# Assets

An **asset** is an object, particle, or any other 2D/3D element in a Blender scene. 

_The Meadow_ contains 6 assets, listed as follows:

1. Fujifilm-based camera
2. Clouds
3. Grass
4. Picture portal
5. Polaroid-based photos
6. Rocks

## Fujifilm-based camera

> Caption: The completed Fujifilm-based camera.

The **Fujifilm-based camera** asset is low-poly rendition of a compact camera. It is based on older versions of the [Fujifilm X100V](https://fujifilm-x.com/en-ca/products/cameras/x100v/), and contains multiple sub-elements, listed as follows:

1. Context Buttons
2. Exposure Compensation Dial
3. Exposure Compensation Dial Notch
4. FN Button
5. Hot Shoe
6. Indicator Lamp
7. LCD Monitor
8. Lens
9. Main Body
10. Selector Buttons
11. Shutter Button
12. Shutter Speed Dial
13. Strap Eyelets
14. Viewfinder Selector

### Context Buttons

> Caption: Picture of Context Buttons.

The **Context Buttons** asset is a small panel on the back face of the camera. It is roughly the same height as the LCD Monitor, and a quarter the width of the monitor.

The Context Buttons asset is made from a cube primitive. It uses no modifiers, and contains one material.

### Exposure Compensation Dial

> Caption: Picture of the Exposure Compensation Dial and the Exposure Compensation Dial Knurling.

The **Exposure Compensation Dial** asset is a cylindrical wheel on the top right section of the camera. It is made from a cylinder primitive. It uses no modifiers and contains one material.

The Exposure Compensation Dial contains a sub-element called the **Exposure Compensation Dial Knurling**. The [knurling](https://en.wikipedia.org/wiki/Knurling) is situated along the outermost rim of the Exposure Compensation Dial. 

The Exposure Compensation Dial Knurling is made from a cube primitive. The cube is reshaped into a four-sided pyramid, with its base placed against the outermost rim of the Exposure Compensation Dial. The Exposure Compensation Dial Knurling uses two [Array](https://github.com/Ecanus/Crow/wiki/Glossary#array-modifier) modifiers to create several multiples of the four-sided pyramids around the dial. The Exposure Compensation Dial Knurling contains one material.

### Exposure Compensation Dial Notch

> Caption: Picture of the Exposure Compensation Dial Notch.

The **Exposure Compensation Dial Notch** asset is a small, box-shaped artifact adjacent to the Exposure Compensation Dial. It is made from a cube primitive. It uses no modifiers and contains two materials. One material outer surface, and the other material for the inner section of the notch.

### FN Button

> Caption: Picture of the FN Button.

The **FN Button** asset is a cylindrical button on the top right of the camera. It is made from a cylinder primitive. It uses no modifiers and contains one material.

### Hot Shoe

> Caption: Picture of the camera Hot Shoe.

The **Hot Shoe** asset is box-shaped slot on top of the camera. It is made from a cube primitive. It uses a [Solidify](https://github.com/Ecanus/Crow/wiki/Glossary#solidify-modifier) modifier and contains one material.

The Hot Shoe consists of two sub-elements:

1. Hot Shoe Rings
2. Hot Shoe Inner

The **Hot Shoe Rings** are four separate circular detailings. Each of the four circular detailings is made from a cylinder primitive. This asset uses no modifiers and contains one material.

The **Hot Shoe Inner** is an elongated semi-circle shaped object. The Hot Shoe Inner is made from a cube primitive. It uses no modifiers and contains one material.

### Indicator Lamp

> Caption: Picture of the Indicator Lamp.

The **Indicator Lamp** asset is a small, circular element on the back face of the camera. It is made from a cylinder primitive. It uses no modifiers and contains one material.

### LCD Monitor

> Caption: Picture of the LCD Monitor.

The **LCD Monitor** asset is a large, rectangular element on the back face of the camera. It is made from a cube primitive. It uses no modifiers and contains two materials. One material for the outer border, and the other material for the screen.

### Lens

> Caption: Picture of the camera lens.

The **Lens** asset is a cylindrical extrusion on the front face of the camera. It is made from a cylinder primitive. The Lens asset uses no modifiers and contains three materials:

1. One material for the lens body.
2. One material for the lens glass.
3. One material for the inner lens elements.

The Lens contains two further sub-elements:

1. The Aperture Ring Knurling
2. The Focus Ring Knurling

Both the **Aperture Ring Knurling** and **Focus Ring Knurling** are elongated box-like elements. The Aperture Ring Knurling is situated on the handles of the camera's aperture ring. The Focus Ring Knurling is situated along the rim of the camera's focus ring.

Both the Aperture Ring Knurling and Focus Ring Knurling are made from a cube-primitive. Both the Aperture Ring Knurling and Focus Ring Knurling use an Array Modifier to create several multiples of an elongated cube on surface of the aperture ring handles and focus ring rim, respectively. Both knurling assets contain one material.

### Main Body

> Caption: Picture of the camera Main Body.

The **Main Body** asset is the largest sub-element of the Fujifilm-based camera. It is a box-like object made from a cube primitive. It uses no modifiers and contains six materials:

1. One material for the darker mid-section.
2. One material for the lighter outer sections.
3. One material for the viewfinder window.
4. One material for the darker lenses.
5. One material for the clear lenses.
6. One material for the dark dials.

### Selector Buttons

> Caption: Picture of Selector Buttons.

The *Selector Buttons* asset is a group of four circular elements. The Selector Buttons are on the back face of the camera. Each element is made from a cylinder primitive. The Selector Buttons asset uses no modifier and contains one material.

### Shutter Button

> Caption: Picture of Shutter Button.

The **Shutter Button* asset is a cylindrical button on the top right of the camera. It is made from a cylinder primitive. It uses no modifier and contains one material.

### Shutter Speed Dial

> Caption: Picture of Shutter Speed Dial

The **Shutter Speed Dial** asset is a cylindrical wheel on the top right section of the camera. It is made from a cylinder primitive. It uses no modifiers and contains one material.

The Shutter Speed Dial contains a sub-element called the **Shutter Speed Dial Knurling**. The [knurling](https://en.wikipedia.org/wiki/Knurling) is situated along the outermost rim of the Shutter Speed Dial. 

The Shutter Speed Dial Knurling is made from a cube primitive. The cube is reshaped into a four-sided pyramid, with its base placed against the outermost rim of the Shutter Speed Dial. The Shutter Speed Dial Knurling uses two [Array](https://github.com/Ecanus/Crow/wiki/Glossary#array-modifier) modifiers to create several multiples of the four-sided pyramids around the dial. The Shutter Speed Dial Knurling contains one material.

### Strap Eyelets

> Caption: Picture of Strap Eyelet.

The **Strap Eyelet** asset is a ring-like projection on either side of the camera. There are two Strap Eyelet assets in the Fujifilm-based camera. Neither Strap Eyelet uses a modifier. Both Strap Eyelet assets contain one material.

### Viewfinder Selector

> Caption: Picture of Viewfinder Selector

The **Viewfinder Selector** asset is a circular element with an upper extrusion. It is on the front face of the camera. It uses no modifiers and contains three materials:

1. One material for the main element.
2. One material for the inner circular face.
3. One material for the indent of the upper extrusion.

## Clouds

> Caption: Picture of Clouds.

The **Clouds** asset uses a [plane](https://github.com/Ecanus/Crow/wiki/Glossary#plane) with shader nodes to render and simulate cumulus clouds effects. It has no modifiers and contains one texture.

The shader for the Clouds asset includes the following nodes:

- Noise texture
- Voronoi texture
- Gradient texture

Keyframes are inserted on the rotation of the X and Y coordinates of Voronoi textures to simulate the movement of clouds.

## Grass

> Caption: Picture of Grass.

The **Grass* asset uses a [plane](https://github.com/Ecanus/Crow/wiki/Glossary#plane) with a Particle System to simulate grass. It has a Particle System modifier and one material.

The material for the Grass asset uses two separate Color Ramps to simulate grass blown in the wind. The nodes and desired effects are as follows:

- Keyframes on the location of X and Y coordinates of a Noise texture, to replicate shadows on the grass.
- Keyframes on the location of X coordinates of a Wave texture, to replicate waves of wind against the grass.

A **Turbulence** object sways the blades of the Grass asset in random directions. A keyframe is inserted on the rotation of the Y coordinate of the Turbulence object.

A **Wind** object sways the blades of the Grass asset in a specified direction.

### 
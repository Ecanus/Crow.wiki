# Scope

This document covers the design and development of all assets used in the scene _The Meadow_ for _Default to Us_' social media posts. This document is not a tutorial, and assumes basic competence in Blender.

This document is aimed at the following audiences:

* Readers familiar with [Blender](https://www.blender.org/), or other 3D software.

* Readers familiar with [Default to Us](https://github.com/Ecanus/Crow/wiki/Default-to-Us) social media posts.

## Table of contents

* [The Meadow](https://github.com/Ecanus/Crow/wiki/Scene-%E2%80%90-The-Meadow/#the-meadow)

* [Assets](https://github.com/Ecanus/Crow/wiki/Scene-%E2%80%90-The-Meadow#assets)

  * [Fujifilm-based camera](https://github.com/Ecanus/Crow/wiki/Scene-%E2%80%90-The-Meadow/#fujifilm-based-camera)

# The Meadow

**_The Meadow_** is a scene in animated 3D vignettes for _Default to Us'_ social media promotion. _The Meadow_ appears in all animated vignettes as the transitionary scene that houses the picture portal.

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

The Fujifilm-based camera is low-poly rendition of a compact camera. It is based on older versions of the [Fujifilm X100V](https://fujifilm-x.com/en-ca/products/cameras/x100v/), and contains multiple sub-elements, listed as follows:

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
13. Spot Light
14. Strap Eyelets
15. Viewfinder Selector

### Context Buttons

> Caption: Picture of the Exposure Compensation Dial and the Exposure Compensation Dial Knurling.
The **Context Buttons** asset is a small panel on the back face of the camera. It is roughly the same height as the LCD Monitor, and a quarter the width of the monitor.

The Context Buttons asset is made from a cube primitive. It uses no modifiers, and contains one material.

### Exposure Compensation Dial

> Caption: Picture of the Exposure Compensation Dial and the Exposure Compensation Dial Knurling.

The **Exposure Compensation Dial** asset is a cylindrical wheel on the top right section of the camera. It is made from a cylinder primitive. It uses no modifiers and contains one material.

The Exposure Compensation Dial contains a sub-element called the **Exposure Compensation Dial Knurling**. The [knurling](https://en.wikipedia.org/wiki/Knurling) is situated along the outermost rim of the Exposure Compensation Dial. 

The Exposure Compensation Dial Knurling is made from a cube primitive. The cube is reshaped into a four-sided pyramid, with the base placed against the outermost rim of the Exposure Compensation Dial. The Exposure Compensation Dial Knurling uses two array modifiers to create several multiples of the four-sided pyramids around the dial. It contains one material.

### Exposure Compensation Dial Notch

> Caption: Picture of the Exposure Compensation Dial Notch.

The **Exposure Compensation Dial Notch** asset is a small, box-shaped artifact adjacent to the Exposure Compensation Dial. It is made from a cube primitive. It uses no modifiers and contains two materials.

### FN Button

The **FN Button** is a cylindrical button on the top right of the camera. It is made from a cylinder primitive. It uses no modifiers and contains one maerial.

### Hot Shoe


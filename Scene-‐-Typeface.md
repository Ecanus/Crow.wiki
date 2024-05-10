# Scope

This document lists the designs of all assets used in the scene _Typeface_ for _Default to Us_' social media posts. This document is not a tutorial, and assumes basic competence in Blender.

This page assumes the following knowledge:

* Familiarity with [Blender](https://www.blender.org/), or other 3D software.

* Familiarity with [Default to Us](https://github.com/Ecanus/Crow/wiki/Default-to-Us) social media posts.

## Table of contents

* [Typeface](https://github.com/Ecanus/Crow/wiki/Scene-%E2%80%90-Typeface/#typeface)

* [Assets](https://github.com/Ecanus/Crow/wiki/Scene-%E2%80%90-Typeface/#assets)
  
  * [Book](https://github.com/Ecanus/Crow/wiki/Scene-%E2%80%90-Typeface/#book)
  * [Coaster](https://github.com/Ecanus/Crow/wiki/Scene-%E2%80%90-Typeface#coaster)
  * [Desk](https://github.com/Ecanus/Crow/wiki/Scene-%E2%80%90-Typeface#desk)
  * [Desk mat](https://github.com/Ecanus/Crow/wiki/Scene-%E2%80%90-Typeface#desk-mat)
  * [Fountain pen](https://github.com/Ecanus/Crow/wiki/Scene-%E2%80%90-Typeface#fountain-pen)
  * [Mechanical pencil](https://github.com/Ecanus/Crow/wiki/Scene-%E2%80%90-Typeface#mechanical-pencil)
  * [Numpad](https://github.com/Ecanus/Crow/wiki/Scene-%E2%80%90-Typeface#numpad)
  * [Room](https://github.com/Ecanus/Crow/wiki/Scene-%E2%80%90-Typeface#room)
  * [Stool](https://github.com/Ecanus/Crow/wiki/Scene-%E2%80%90-Typeface#stool)
  * [Teacup](https://github.com/Ecanus/Crow/wiki/Scene-%E2%80%90-Typeface#teacup)

# Typeface

![Picture of Typeface scene. In view is a numpad, cup of tea, pen, pencil, book and desk mat.](https://github.com/Ecanus/Crow/blob/901e54bcef5f172f9516cc99626a374bbc34a54c/Images/Default_to_Us/Scene_Typeface/Typeface.png)
> Typeface scene.

**_Typeface_** is a scene in an animated 3D vignette for _Default to Us'_ social media promotion. This scene appears in a vignette with the same name. 

Below are the specifications for this scene:

* _Total length (frames)_: 1440 frames
* _Total length (seconds)_: 48 seconds

# Assets

An **asset** is an object, particle, or any other 2D/3D element in a Blender scene.

_Typeface_ contains 10 assets, listed as follows:

* Book
* Coaster
* Desk
* Desk mat
* Fountain pen
* Mechanical pencil
* Numpad
* Room
* Stool
* Teacup

## Book

![The Book asset. A render of an open book with one page being turned.](https://github.com/Ecanus/Crow/blob/0b9489790dd14526fb4ea4c82fe8db73efb03739/Images/Default_to_Us/Scene_Typeface/Book.png)
> The Book.

The **Book** asset is a low-poly object rendered as an open book. It contains four sub-elements, listed as follows:

* Base pages
* Binding
* Book cover
* Page

### Additional info

* [How to make a book by CBaileyFilm](https://www.youtube.com/watch?v=MWmFUOllWN8&t=723s&ab_channel=CBaileyFilm)

---

### Base pages

The **Base pages** asset is a box-like object resembling multiple pages in a book. It uses a cube primitive as its base. It has one material, and three modifiers. The modifiers are as follows:

1. [Mirror modifier](https://github.com/Ecanus/Crow/wiki/Glossary#mirror-modifier)
2. [Bevel modifier](https://github.com/Ecanus/Crow/wiki/Glossary#bevel-modifier)
3. [Subdivision modifier](https://github.com/Ecanus/Crow/wiki/Glossary#subdivision-modifier)

### Binding

The **Binding** asset is a rectangular object resembling a book binding. It uses a cube primitive as its base. It has no modifiers and contains one material.

### Book cover

The **Book cover** asset is a rectangular object in the shape of a book cover. It uses a cube primitive as its base, has no modifiers, and contains one material.

### Page

The **Page** asset is a rectangular object resembling a turned page in a book. It uses a cube primitive as its base. It contains one material and has two modifiers. The modifiers are as follows:

1. [Subdivision modifier](https://github.com/Ecanus/Crow/wiki/Glossary#subdivision-modifier)
2. [Solidify modifier](https://github.com/Ecanus/Crow/wiki/Glossary#solidify-modifier)

## Coaster

![The coaster asset. A disk-like object.](https://github.com/Ecanus/Crow/blob/0b9489790dd14526fb4ea4c82fe8db73efb03739/Images/Default_to_Us/Scene_Typeface/Coaster.png)
> The Coaster.

The **Coaster** asset is a disk-like object. It uses a circle as its base. It has no modifiers and contains one material.

## Desk

![The Desk asset. A hanging desk mounted to the wall of the room in the Typeface scene.](https://github.com/Ecanus/Crow/blob/0b9489790dd14526fb4ea4c82fe8db73efb03739/Images/Default_to_Us/Scene_Typeface/Desk.png)
> The Desk.

The **Desk** asset is a box-like object with braces beneath it. It uses a cube as its base. It has no modifiers, and contains one material.

### Additional info

* [Procedural Wood Material by Lachlan Sarv](https://www.youtube.com/watch?v=jDEijCwz6to&ab_channel=LachlanSarv)

## Desk mat

![The Desk mat asset. A large mousepad-based element for the Typeface scene.](https://github.com/Ecanus/Crow/blob/0b9489790dd14526fb4ea4c82fe8db73efb03739/Images/Default_to_Us/Scene_Typeface/Desk_Mat.png)
> The Desk mat.

The **Desk mat** asset is a flat, rectangular object placed on the Desk asset. The Desk mat asset uses a cube as its base. It has four materials and uses a [Solidify modifier](https://github.com/Ecanus/Crow/wiki/Glossary#solidify-modifier). The materials are as follows:

* A light green material.
* A medium green material.
* A dark green material.
* A beige material.

## Fountain pen

![The Fountain pen asset and pen cover. This object sits on the Desk asset in the Typeface scene.](https://github.com/Ecanus/Crow/blob/0b9489790dd14526fb4ea4c82fe8db73efb03739/Images/Default_to_Us/Scene_Typeface/Fountain_Pen.png)
> The Fountain pen.

The **Fountain pen** asset is a cylindrical object resembling a fountain pen. It contains three sub-elements, listed as follows:

* Pen body
* Pen cover
* Pen nib

### Pen body

The **Pen body** asset is a baton-like object in the shape of the body of a fountain pen. It uses a cube as its base. It has no modifiers and contains two materials. The materials are as follows:

* A black material for the main body.
* A gold material for the highlights.

### Pen cover

The **Pen cover** is a cylindrical object placed beside the Pen body asset. The Pen cover asset uses a cube as its base, has no modifiers, and contains two materials. The materials are as follows:

* A black material for the main Pen cover.
* A gold material for the highlights.

### Pen nib

The **Pen nib** is a diamond-shaped object appended to the Pen body asset. It uses a cube as its base. It has no modifiers and contains one material.

## Mechanical pencil

![The Mechanical pencil asset. This object sits on the Desk asset in the Typeface scene.](https://github.com/Ecanus/Crow/blob/0b9489790dd14526fb4ea4c82fe8db73efb03739/Images/Default_to_Us/Scene_Typeface/Mechanical_Pencil.png)
> The Mechanical pencil.

The **Mechanical pencil** asset is a cylindrical object modelled in the shape of a mechanical pencil. It uses a cube as its base. It has no modifiers and contains two materials. The materials are as follows:

* A black material for the base of the mechanical pencil.
* A silver material for the highlights of the mechanical pencil.

## Numpad

![The Numpad asset. It sits on the Desk asset. It uses text assets during the animation vignette.](https://github.com/Ecanus/Crow/blob/0b9489790dd14526fb4ea4c82fe8db73efb03739/Images/Default_to_Us/Scene_Typeface/Numpad.png)
> The Numpad.

The **Numpad** asset is a box-like object resembling a numeric keypad. It contains four sub-elements, listed as follows:

* Numpad body
* Numpad keycaps
* Numpad knob
* Numpad text

### Additional info

* [Keyframing string of text object (BlenderArtists.org)](https://blenderartists.org/t/keyframing-string-of-text-object/1356227/10)

---

### Numpad body

The **Numpad body** is the largest part of the Numpad asset. It is a box-like object with a cube as its base. It has no modifiers and uses two materials. The two materials are as follows:

* A green material for the main body.
* A black material for the interior of indents.

### Numpad keycaps

The **Numpad keycaps** asset is multiple box-like objects contained within the Numpad body asset. The Numpad keycaps asset uses a cube as its base. It has no modifiers, and contains three materials. The materials are as follows:

* A material for green keycaps.
* A material for beige keycaps.
* A material for brown keycaps.

### Numpad knob

The **Numpad knob** asset is a cylindrical dial-like object in the top-right corner of the Numpad asset. The Numpad knob asset uses a cylinder as its base. It has no modifier, and contains two materials. The materials are as follows:

* A light green material for the knob's interior.
* An olive green material for the knob's exterior.

### Numpad text

The **Numpad text** asset is a collection of text objects in Blender. Each text object has multiple [keyframes](https://github.com/Ecanus/Crow/wiki/Glossary#keyframe) on a [Slice String geometry node](https://github.com/Ecanus/Crow/wiki/Glossary#slice-string-geometry-node). These keyframes allow the text value to change in the [Timeline](https://github.com/Ecanus/Crow/wiki/Glossary#timeline).

## Room

![The Room asset where the Typeface scene takes place.](https://github.com/Ecanus/Crow/blob/0b9489790dd14526fb4ea4c82fe8db73efb03739/Images/Default_to_Us/Scene_Typeface/Room.png)
> The Room.

The **Room** asset is the approximation of a bedroom, used as the main setting for the Typeface scene. It uses a plane as its base. It has two faces joined at ninety-degrees. One face represents the wall; the other face represents the floor. The Room asset has no modifier and contains three materials. The three materials are as follows:

* One material for the floor.
* One material for the wall.
* One material for the wall's baseboard.

## Stool

![The Stool asset. It stands beneath the Table asset in the Typeface scene.](https://github.com/Ecanus/Crow/blob/0b9489790dd14526fb4ea4c82fe8db73efb03739/Images/Default_to_Us/Scene_Typeface/Stool.png)
> The Stool.

The **Stool** asset is an object based on a sitting stool. It contains three sub-elements, listed as follows:

* Stool cushion
* Stool cushion buttons
* Stool legs

### Stool cushion

The **Stool cushion** asset is a cylindrical object placed on top of the Stool legs asset. The Stool cushion asset uses a cube as its base. It has no modifier and uses one material.

### Stool cushion buttons

The **Stool cushion buttons** asset is a group of disk-like objects placed on top of the Stool cushion asset. The Stool cushion buttons asset uses a cube as its base. It has no modifier and uses one material.

### Stool legs

The **Stool legs** asset is a conjoined unit of four box-like objects. It stands directly beneath the Stool cushion asset. The Stool legs asset uses a cube as its base. It has no modifier, and contains one material. 

## Teacup

![The Tea asset. It sits on the Desk asset in the Typeface scene. Steam animates above the Tea.](https://github.com/Ecanus/Crow/blob/0b9489790dd14526fb4ea4c82fe8db73efb03739/Images/Default_to_Us/Scene_Typeface/Tea.png)
> The Teacup.

The **Teacup** asset is a cylindrical object rendering a cup. It uses a circle as its base. It has a [Subdivision modifier](https://github.com/Ecanus/Crow/wiki/Glossary#subdivision-surface-modifier), and contains one material. The Teacup asset contains two other sub-elements, listed as follows:

* Tea
* Steam

### Additional info

* [Anime Style Shader by Mario Liang](https://www.youtube.com/watch?v=0XWP4K0GwK0&ab_channel=MarioLiang)
* [Simple Steam Animation by Fox Den](https://www.youtube.com/watch?v=Xn2o0TUiIpg&ab_channel=FoxDen)

---

### Tea

The **Tea** asset is a flat object within the Teacup asset. The Tea asset uses a circle as its base. It has no modifier and contains one material.

### Steam

The **Steam** asset is a flat object above the Teacup asset. It uses a plane as its base. It has one material, and renders steam effects using shader nodes. 

A keyframe on a vector manipulates the noise texture of the Steam asset to simulate movement.

The Steam asset has one Geometry Node modifier to subdivide its mesh. The subdivision prevents deformation of the steam effects when the Steam asset is scaled.

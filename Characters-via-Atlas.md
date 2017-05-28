# Table of contents

* [Introduction](#introduction)
* [Getting the assets](#getting-the-assets)
* [Requirements](#requirements)
* [Image processing](#image-processing)
* [Atlas and you](#atlas-and-you)
* [Sharing is caring](#sharing-is-caring)

## Introduction

TO be simple and blunt, MO is a fancy IRC chatroom which uses characters sprites (the VN kind) to represent the user.
Because MO is open source and all, the idea is, to have members create their own characters and share them with the community.
This however can't be done without knowing the procedure how characters are made.
This page will cover the methode used to create the necessairy files that are used in the MO's engine.

## Getting the assets

It should be mentioned that the acquisition of character sprites is entirely up to the person in question. How said sprites are acquired soley depend on the member. 

?? Extraction links, spritersres, accountability??

## Requirements

For sprite processing, the following things should be in possession of the user:
* Image processing program (like GIMP or Photoshop)
* Python and Kivy wheel
* Geroge sprite
* Character sprites

## Image processing

Intro

Text about height, max pixels and Geroge + transparancy

Text about icons and avatar

## Atlas and you

### Naming

Before the sprites or icons can be turned into a .atlas file, they will need to be named and put into individual folders.
The name of the sprites and icons should be as following:

![](https://cdn.discordapp.com/attachments/257678007026712579/318416377083854850/unknown.png)

![](https://cdn.discordapp.com/attachments/257678007026712579/318416464128245770/unknown.png)

Note how the numbers correspond with the used sprite and icons. If this were not the case, then MO will use another icon (example. x-1) for sprite x.

Two digit numbering only works if the sprite count is equal or under 99, with the use of more than 99 sprites numbering should contain triple digits. This also applies the other way around, if the sprite count is equal or under 9, single digits can be used.

### How to Atlas

With everything placed in its own folder, the magic can finally begin.
After opening cmd, cd to the directory that has the sprites:

    cd C:\Whatever\Characters\Sprites

Before you Atlas the sprites however, it should be known that atlas creates one big image file containing all the sprites (or icons). This means that total dimensions of the image is

Continue when I feel like it

## Sharing is caring

Text

FOR THE LOVE OF GOD, I NEED TO PROOFREAD AND ACTUALLY CHECK SPELLING
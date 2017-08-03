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

So you want to get that slutty waifu from [Insert H-VN title] and put it in MO?
Only problem is that you don't have the sprites. Then google is your friend, abuse the search algorithms to your advantage by finding the right tools to extract that one VN.
How you do this is entirely up to you and you alone are accountable for it.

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
After opening cmd, cd to the directory that has the sprites (exclusively):

    cd C:\Whatever\Characters\Sprites

Before you Atlas the sprites however, it should be known that atlas creates one big image file containing all the sprites (or icons). Usually 6000x6000 is used to make a sprite atlas.

    python -m kivy.atlas sprites (dimensionsX)x(DimensionsY) *.png

Now in the map you will see two new files:
- sprites.atlas
- sprites-0 (1, 2, 3, etc if the dimensions don't cover enough space for all the sprites)

The same will be done within the folder that holds all the icons (usually 500x500)

    cd C:\Whatever\Characters\Icons
    python -m kivy.atlas icons (dimensionsX)x(DimensionsY) *.png

This in turn will create the following in your folder:
- icons.atlas
- icons-0 (1, 2, 3 etc will appear if the dimensions do not cover the total amount)

Next up, the 2 newly created files, of both icons and sprites, will be placed in a folder that is /YourCharacter/. In this folder a text document has to be created called "settings.txt". The contents of the text document should contain the following:

    [character]
    name = [Your Character]
    series = [Your Character's Series]
    sprites = sprites.atlas
    icons = icons.atlas

After the text document has been saved, the only thing left is to include the 60x60 placeholder icon for selection called "avatar". 

With all this you have created your very own character to be used on MO. All that rests now is to see if it works. If it does, you fucked up... or my guide is shit...
It works? Haza!! You did it. Now you can enjoy that slutty character you always wanted to be from that one ambiguous VN, or that one villian that never got the attention he deserved!
BUT ONLY YOU CAN SEE IT. OH NO!!!

## Sharing is caring

ZIP AND DISTRIBUTE.

FOR THE LOVE OF GOD, I NEED TO PROOFREAD AND ACTUALLY CHECK SPELLING
# Table of contents

* [Introduction](#introduction)
* [Getting the assets](#getting-the-assets)
* [Requirements](#requirements)
* [Image processing](#image-processing)
* [Atlas and you](#atlas-and-you)
* [Sharing is caring](#sharing-is-caring)

## Introduction

TO be simple and blunt, MO is a fancy IRC chat room which uses characters sprites (the VN kind) to represent the user.
Because MO is open source and all, the idea is, to have members create their own characters and share them with the community.
This however can't be done without knowing the procedure how characters are made.
This page will cover the method used to create the necessary files that are used in the MO's engine.

## Getting the assets

So you want to get that slutty waifu from [Insert H-VN title] and put it in MO?
Only problem is that you don't have the sprites. Then google is your friend, abuse the search algorithms to your advantage by finding the right tools to extract that one VN.
How you do this is entirely up to you and you alone are accountable for it.


## Requirements

For sprite processing, the following things should be in possession of the user:
* Image processing program (like GIMP or Photoshop)
* Python, Pillow and Kivy wheel
* Geroge sprite
* Character sprites

## Image processing

After acquiring the wanted sprites of the desired character, some processing will be required. This can either be, applying faces to poses, changing pixel dimensions, cutting and altering presented sprites etc.
This all can be attained by using image processing software such as GIMP and photoshop.

MO displays sprites as an .png with a maximum height of 600, this means that the width can vary depending on the sprite. PNG's with a height lower or higher than 600 will not display the sprite as the creator intended it to.
Another thing to note is that PNG's are used because of their transparency, JPEG's won't do.

That VN sprites differ from each other is a common fact, styles differ from artist to artist. This however doesn't mean that two sprites from different series on the same screen can't be an eyesore. The characters displayed in VNs will differ in height, as in they are displayed from the knee up or waist. Mixing two different characters like on screen can make it look like there's a midget standing on a barrel or a giant who's knee deep in a hole.
This is where image processing comes in handy, so that displaying multiple characters from multiple series doesn't make you doubt the existence of giants and dwarves. This is a process called standardizing.

To do this Geroge (George) from the VN Umineko is used. It's known from the VN itself that this character is 1,70 meters high. Using this as a measuring stick characters can be created knowing it'll fit in nicely with the rest. While calculations can be done, it's suggested to do this using feels, such as adjusting the head sizes.
Whatever feels most natural should be used.

The naming of sprites follows the following nomenclature: 
* 01, 02, 03, 04, etc. 
* 001, 002, 003, 004, etc. if the amount of sprites > 100

Simple, no??

After all the sprites have been made, a folder containing the icons for each sprite should be created. These icons show the various faces and are 40x40. The names should correspond with the sprites, if not the icons will represent the wrong sprites.
An avatar should be created alongside these icons, but only one being 60x60. This serves as a placeholder for the selection of the character in the character select menu.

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

Before you Atlas the sprites however, it should be known that atlas creates one big image file containing all the sprites (or icons). You should set the resolution so it holds 10 sprites per Atlas.

    python -m kivy.atlas sprites {dimension_x}x{dimension_y} *.png
E.g.

    python -m kivy.atlas sprites 800x600 *.png

Note how you don't include the brackets in the command.

Now in the map you will see two new files:
- sprites.atlas
- sprites-0 (1, 2, 3, etc if the dimensions don't cover enough space for all the sprites)

The same will be done within the folder that holds all the icons (usually 500x500)

    cd C:\Whatever\Characters\Icons
    python -m kivy.atlas icons {dimension_x}x{dimension_y} *.png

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
It works? Haza!! You did it. Now you can enjoy that slutty character you always wanted to be from that one ambiguous VN, or that one villain that never got the attention he deserved!
BUT ONLY YOU CAN SEE IT. OH NO!!!

## Sharing is caring

ZIP and share the download link in the following doc:
    https://docs.google.com/document/d/1J3cyEQT7lYyCDef76Q7jV7lIdTYlr_mz2BACEf4Jb8Q/edit#
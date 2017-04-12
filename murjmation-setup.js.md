# Murjmation Setup

All the set-up information is kept in **assets/js/murjmation.murjmation-setup.js**

## Create the instance of Murjmation

The first thing we need to do it create an instance of the Murjmation framework

```sh
var murjmation;

murjmation = new Murjmation();
```

## Preload assits
Next we preload all the assets we need for the course.  We use **preload.js** (http://www.createjs.com/preloadjs) to accomplish this. 

The instance of preload.js is created in **assets/js/murjmation/murjmation.js** on line **4838**

The functions for **preload.js** to use the loading bar fall after that line (you can make custom preload bars, we'll discuss that later)

To preload an asset use the following code in the **assets/js/murjmation/murjmation-setup.js file

```sh

mmpl.loadFile("assets/images/buttonReplay.png", false);

```

## Loading and defining sounds to be used in the course

You can use sounds by sampling calling the name set up while loading them.  Sounds files should include .mp3, .ogg, and .wav format

**nameOfSound** - the name of the sound used to play the sound in the course

**notice** the path to the sound files does **NOT** include the extensions

```sh

murjmation.addSound("nameOfSound", "assets/sounds/soundFileName");

```

## Defining sprite sheets

You can define sprite sheets and sprite sheet animations to be used in the course. Images for the sprite sheets should be preloaded with the Preloading assets 

### Defining a sprite sheet

**nameOfSpriteSheet** - The name of the sprite sheet used in the course
**assets/images/spriteSheet.json** - Path to the sprite sheet .json file

```sh

murjmation.addSpriteSheet("nameOfSpriteSheet", "assets/images/spriteSheet.json");

```

### Defining a sprite sheet animation

To play a sprite animation the animation must be defined.

**nameOfSpriteSheet** - The name of the sprite sheet being used, defined using murjmation.addSpriteSheet()

**nameOfSpriteSheetAnimation** - The name of the animation used in the course

**[FRAMES]** - an array of the frames used from the .json file for this animation

**FPS** - Frames per second to play the animation

**loop** - Boolean, true = loop the animation after it's played, false = no loop

**endOfAnimationCallback** - JS function to call every time the animation gets to it's last frame

```sh

murjmation.addSpriteSheetAnimation("nameOfSpriteSheet", "nameOfSpriteSheetAnimation", [FRAMES], FPS, loop, "endOfAnimationCallback");

```

## Adding pages

The main course loads _pages_ into _groups_ to create a single page application.  

### Create a group

If you do not define a group, one will be created for you and all pages below will be loaded into that group

**groupName** - name of the group

```sh

murjmation.addGroup("groupName");

```

### Create new pages

Pages are loaded into the last group created.  Load a page with the code below

**relativePathToThePage.html** - pages are created with normal HTML code

```sh

murjmation.addPage("relativePathToThePage.html");;

```

## Kick-off function

If there is anything that needs to be done after everything is loaded and the course is set then create a *initInteractions()* function and place the items in there.

```sh

function initInteractions() {

    //allows for tool tips - can be removed if you are not using tooltips
    $(document).tooltip();
    
    //add next and previous button functionality
    $(".mm-next").click(function() {

        murjmation.nextPage();
    });

    $(".mm-prev").click(function() {
        murjmation.prevPage();
    });

}

```

## To begin the course

The course is kicked off with a jquery document.ready function

```sh

$(document).ready(function() {

    console.log("murjmation-setup ready");

    //Sets the default duration of the elements
    murjmation.setDefaultDuration(1.5);

    //The div where the content is loaded
    murjmation.setScreen($("#screen"));

    //Messages turned on to show internal webmation information
    murjmation.messagesOn(0);

    //Begin loading the assets
    mmpl.load();

    //Show the progress bar
    murjmation.progressbar.show();
    murjmation.progressbar.setLable("Loading assets");

});

```
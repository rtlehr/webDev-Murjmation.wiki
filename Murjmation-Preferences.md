# Murjmation Preferences

There are several preferences you can set before the the course starts. The preferences are defined in the jQuery document.ready function in the **assets/js/murjmation/murjmation-setup.js** file

```sh
$(document).ready(function() {

    //Murjmation preferences

    //Sets the default duration of the elements
    murjmation.setDefaultDuration(1.5);

    //The div where the content is loaded
    murjmation.setScreen($("#screen"));

    //Messages turned on to show internal webmation information
    murjmation.messagesOn(0);

    //Begin loading the assets
    mmpl.load();

    //Show the progress bar
    // $("#progressBar").progressbar({});
    murjmation.progressbar.show();
    murjmation.progressbar.setLable("Loading assets");

});
```

## setDefaultDuration

This is used to set the duration a transition plays from the time it starts to the time it ends.

**Type** - Number

**Default** - 1 second

Sample - change the duration to 1.5 seconds

```sh

murjmation.setDefaultDuration(1.5);

```

## setDefaultEase

This is used to change the greensock ease in of the transition.

**Type** - String

**Default** - Linear.easeNone (see https://greensock.com/ease-visualizer for ease examples)

Sample - change the ease to Linear.easeIn

```sh

murjmation.setDefaultEase("Linear.easeIn");

```

## setScreen

If the Screen \<div\> ID should be something other than \#screen.  If you change this, be sure the \<div\> id has the same name.

**Type** - String

**Default** - \#screen

Sample - change the \#screen id to \#myScreen

```sh

murjmation.setScreen("myScreen");

```

## messageOn

messageOn is a way to get feedback about what the Murjmation framework is doing.  The options are 0-3, 0 turns the messages of and 1 - 3 gives you more detailed information the higher the number.

To see the message, open the browsers console.

**Type** - Number

**Default** - 0

Sample - Show the highest level of message detail

```sh

murjmation.messageOn(0);

```
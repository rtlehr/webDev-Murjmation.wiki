# Murjmation Preferences

There are several preferences you can set before the the course starts. The preferences are defined in the jQuery document.ready function in the **assets/js/murjmation/murjmation-setup.js** file

```sh
$(document).ready(function() {

    console.log("murjmation-setup ready");
    /*********************
     * 
     * Murjmation preferences
     *
     **********************/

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
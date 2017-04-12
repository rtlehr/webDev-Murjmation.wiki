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
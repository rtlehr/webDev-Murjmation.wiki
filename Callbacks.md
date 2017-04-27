A callback is a JavaScript function that exists in the **window** scope that gets called after an event.

## Order Callbacks are called

It's important to understand the order the callbacks get called

1. murjmationPageIn
1. Custom page in callback
1. murjmationElementIn
1. custom element in callback
1. custom element out callback
1. murjmationElementOut
1. Custom page out callback
1. murjmationPageOut

## Course Callbacks 

There are four callbacks that, if they exist, get called every time an action happens.  

**murjmationPageIn**

Called every time a new page moves into the SCREEN DIV

```sh

     function murjmationPageIn() {
          console.log("--- murjmationElementOut");
     }

```
**murjmationElementIn**

Called every time an element moves into its resting place

```sh

     function murjmationElementIn() {
          console.log("--- murjmationElementIn");
     }

```
**murjmationElementOut**

Called every time an element moves out of its resting place

```sh

     function murjmationElementOut() {
          console.log("--- murjmationElementOut");
     }

```
**murjmationPageOut**

Called every time a page moves out of the SCREEN DIV

```sh

     function murjmationPageOut() {
          console.log("--- murjmationPageOut");
     }

```

## Element callbacks

These are callbacks you put directly on the element who's action calls them

**mm-inSoundCallback**

function to be called when the PAGE in sound is finished playing

```sh
     
     <div id="largeIcon" class="mm-element animin-revealVert mm-animateIn"
          mm-inSoundCallback="nameOfFunctionToCall">
          CONTENT
     </div>
     
```

**mm-outSoundCallback**

function to be called when the PAGE out sound is finished playing

```sh
     
     <div id="largeIcon" class="mm-element animin-revealVert mm-animateIn"
          mm-outSoundCallback="nameOfFunctionToCall">
          CONTENT
     </div>
     
```

**mm-pageincallback**

function to be called when the PAGE in sound is finished playing

```sh
     
     <div id="largeIcon" class="mm-element animin-revealVert mm-animateIn"
          mm-pageincallback="nameOfFunctionToCall">
          CONTENT
     </div>
     
```

**mm-pageoutcallback**

function to be called when the PAGE in sound is finished playing

```sh
     
     <div id="largeIcon" class="mm-element animin-revealVert mm-animateIn"
          mm-pageoutcallback="nameOfFunctionToCall">
          CONTENT
     </div>
     
```

**mm-onClickCallback**

function to be called when the PAGE in sound is finished playing

```sh
     
     <div id="largeIcon" class="mm-element animin-revealVert mm-animateIn"
          mm-onClickCallback="nameOfSoundToPlay">
          CONTENT
     </div>
     
```

**mm-inCallback**

function to be called when a Murjmation element is finished in transitioning

```sh
     
     <div id="largeIcon" class="mm-element animin-revealVert mm-animateIn"
          mm-inCallback="nameOfSoundToPlay">
          CONTENT
     </div>
     
```

**mm-outCallback**

function to be called when a Murjmation element is finished out transitioning

```sh
     
     <div id="largeIcon" class="mm-element animin-revealVert mm-animateIn"
          mm-outCallback="nameOfSoundToPlay">
          CONTENT
     </div>
     
```

## Javascript callbacks

These are Javascript functions that can add a callback to an element using code.

**addOnClickCallback("elementID","functionToCall()","pageName")**

add a click to a Murjmation element

 elementID {string} - ID of the element to be used

 callback {string} - javascript function to call (Function MUST live in the window scope) You can add params to the callback by adding (param1,param1,...) after the call back name

 pageName {string} - Name of page element lives in (optional)

```sh

     function addElement()
     {
          addOnClickCallback(elementID,functionToCall,pageName);
     }

```
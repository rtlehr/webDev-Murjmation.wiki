A call back is a JavaScript function that gets called after an event.

## Order Callbacks are called

It's important to understand the order the callbacks get called

1. murjmationPageIn
1. Custom page in callback
1. murjmationElementIn
1. custom element in callback
1. murjmationElementOut
1. custom element out callback
1. murjmationPageOut
1. Custom page out callback

## Course Callbacks 

There are four call backs that happen every time an action happens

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

## Custom callbacks

**mm-inSoundCallback**

**mm-outSoundCallback**

**mm-pageincallback**

**mm-pageoutcallback**

**mm-onClickCallback**

**mm-inCallback**

**mm-outCallback**
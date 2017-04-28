# Sounds

**mm-inFinishedSound**

Add a sound and callback (optional) when an element finishes transitioning IN

soundToPlay - name of sound to play
soundCallback - callback to be called (optional)

```sh

<div id="elementID" class="mm-element animin-revealVert"
          mm-inFinishedSound="soundToPlay,soundCallback">
          CONTENT
     </div>

```

**mm-outFinishedSound**

Add a sound and callback (optional) when an element finishes transitioning OUT

soundToPlay - name of sound to play
soundCallback - callback to be called (optional)

```sh

     <div id="elementID" class="mm-element animin-revealVert"
          mm-outFinishedSound ="soundToPlay,soundCallback">
          CONTENT
     </div>

```
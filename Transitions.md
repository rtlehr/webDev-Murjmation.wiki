## Set Up

To make an element move, it must live in the Murjmation world, you do that by adding the class "mm-element" to an HTML element.

```sh
     <div id="elementID" class="mm-element">
          CONTENT
     </div>
```

Next, we add the transition by including it in the class of the element

```sh
     <div id="elementID" class="mm-element animin-revealVert">
          CONTENT
     </div>
```

**NOTE:** the prefix "animin-" tells Murjmation this is the IN transition of the element, "animout-" is the prefix that sets up the elements OUT transition.

```sh
     <div id="elementID" class="mm-element animin-revealVert animout-concealVert">
          CONTENT
     </div>
```

You can combine transition by separating them with a ":"

```sh
     <div id="elementID" class="mm-element animin-revealVert:slideInDown">
          CONTENT
     </div>
```

If you want the IN transition to play as soon as the page has completed entering, add the class "mm-animateIn"

```sh
     <div id="largeIcon" class="mm-element animin-revealVert mm-animateIn">
          CONTENT
     </div>
```

If you want the OUT transition to play before the page leaves, add the class "mm-animateOut"

```sh
     <div id="elementID" class="mm-element animin-revealVert animout-concealVert mm-animateIn mm-animateOut">
          CONTENT
     </div>
```

### Change the ease type

You can change the ease type of the transition by using the **mm-outease** and **mm-inease** attributes
mm-outease.  Look at the Greensock ease types for the eases available.

```sh
     <div id="elementID" class="mm-element animin-revealVert"
          mm-inease="easeIn">
          CONTENT
     </div>
```

## Transition types

**concealHorz**

**concealVert**

**fadeIn**

Fades in the element from 0% opacity to 100%

**fadeOut**

Fades out the element from 100% opacity to 0%

**revealHorz**

**revealVert**

**scaleIn**

Scales in the element from 0% scale to 100% (the origin point is the center of the element)

**scaleOut**

Scales out the element from 100% scale to 0% (the origin point is the center of the element)

**slideInDown**

Moves the element from the outside of the top edge of the elements parent div to it's CSS location

**slideInLeft**

Moves the element from the outside of the right edge of the elements parent DIV to it's CSS location

**slideInRight**

Moves the element from the outside of the left edge of the elements parent DIV to it's CSS location

**slideInUp**

Moves the element from the outside of the bottom edge of the elements parent DIV to it's CSS location

**slideOutDown**

Moves the element from its CSS location to outside the parent DIV bottom edge

**slideOutLeft**

Moves the element from its CSS location to outside the parent DIV left edge

**slideOutRight**

Moves the element from its CSS location to outside the parent DIV right edge

**slideOutUp**

Moves the element from its CSS location to outside the parent DIV top edge

**wipeInDown**

wipes in the element from the top edge to the bottom

**wipeInLeft**

wipes in the element from the right edge to the left

**wipeInRight**

wipes in the element from the left edge to the right

**wipeInUp**

wipes in the element from the bottom edge to the top

**wipeOutDown**

wipes out the element from the top edge to the bottom

**wipeOutLeft**

wipes out the element from the right edge to the left

**wipeOutRight**

wipes out the element from the left edge to the right

**wipeOutUp**

wipes out the element from the bottom edge to the top
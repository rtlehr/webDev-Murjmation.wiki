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

## Transition types

**concealHorz**

**concealVert**

**fadeIn**

**fadeOut**

**revealHorz**

**revealVert**

**scaleIn**

**scaleOut**

**slideInDown**

**slideInLeft**

**slideInRight**

**slideInUp**

**slideOutDown**

**slideOutLeft**

**slideOutRight**

**slideOutUp**

**wipeInDown**

**wipeInLeft**

**wipeInRight**

**wipeInUp**

**wipeOutDown**

**wipeOutLeft**

**wipeOutRight**

**wipeOutUp**


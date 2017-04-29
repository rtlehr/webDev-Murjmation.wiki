## Attribute interaction

these are attributes you can add to a Murjmation element to add interactivity to it.
**mm-animationOnInComplete**

Used to chain Murjmation transitions.  When this element is finished it IN transition, then the **idOfElementToAnimate** will transition.

If both an in and out transition exist on the **idOfElementToAnimate** then this will cycle them, if only the IN transition exists, then this will loop it.

to transition more than one element, separate them with a ","

_NOTE_ - the **idOfElementToAnimate** must be set up with Murjmation transition to run

```sh

<div id="iconBlue" class="mm-element animin-fadeIn mm-animateIn"
mm-animationOnInComplete="idOfElementToAnimate">

 CONTENT
							
</div>

```

***

**mm-animationOnOutComplete**

Used to chain Murjmation transitions.  When this element is finished it OUT transition, then the **idOfElementToAnimate** will transition.

If both an in and out transition exist on the **idOfElementToAnimate** then this will cycle them, if only the IN transition exists, then this will loop it.

to transition more than one element, separate them with a ","

_NOTE_ - the **idOfElementToAnimate** must be set up with Murjmation transition to run

```sh

<div id="iconBlue" class="mm-element animin-fadeIn mm-animateIn"
mm-animationOnInComplete="idOfElementToAnimate">

 CONTENT
							
</div>

```

***

**mm-onClickAnimateElement**

add a click function to a Murjmation element that will transition another.

to transition more than one element, separate them with a ","

```sh

<div id="iconBlue" class="mm-element animin-fadeIn mm-animateIn" mm-indelay="0.5" mm-duration="2"
mm-onClickAnimateElement="iconBlue">

 CONTENT
							
</div>

```

***

**mm-onClickCallback**

add a click callback to a javascript function.  You can add attributes by adding a () and separated by ","

sample 

mm-onClickCallback="jsFunctionToCall('this','that',5)"
```sh

<div id="iconBlue" class="mm-element animin-fadeIn mm-animateIn" mm-indelay="0.5" mm-duration="2"
mm-onClickCallback="jsFunctionToCall">

 CONTENT
							
</div>

```

***

**mm-onClickNavigateTo**

Allows you to navigate to a different page in the course
sample 

mm-onClickCallback="jsFunctionToCall('this','that',5)"
```sh

<div id="iconBlue" class="mm-element animin-fadeIn mm-animateIn" mm-indelay="0.5" mm-duration="2"
mm-onClickNavigateTo ="divIDOfThePage">

 CONTENT
							
</div>

```
**

## Javascript Interaction

These are items you can add to javascript function to add interactivity to Murjmation elements

NOTE: these will add the class "clickable" to the element if it does not exist.

**addOnClickCallback(ELEMENT NAME, FUNCTION NAME)**

Add a javascript callback to an element

***

**addOnClickanimateElement(ELEMENT NAME, ELEMENT TO ANIMATE)**

Transition an element when another element is clicked. 

***

**addOnClickSound(ELEMENT NAME, SOUND NAME)**

Add sound to an element when it is clicked

***

**addMouseoverSound(ELEMENT NAME, SOUND NAME)**

Add mouse over sound to an element

***

**addMouseoutSound(ELEMENT NAME, SOUND NAME)**

Add a mouse out sound to an element

***

**animateElement(NAME OF ELEMENT)**

toggles IN and OUT animations of an element using it's name. If an element does NOT have both and IN and OUT transition, this well only play the IN animation.

***

**animateElementIn(NAME OF ELEMENT)**

Animate an elements IN transition.

***

**animateElementOut(NAME OF ELEMENT)**

Animate an elements OUT transition.

***

## Remove Interactions

NOTE: these will remove the class "clickable" from the element if it exist.

**removeOnClickCallback(ELEMENT NAME)**

Remove a javascript callback to an element

***

**removeOnClickAnimation(ELEMENT NAME)**

Remove the onClick that runs the transition of an element from another element. 

***

**removeOnClickSound(ELEMENT NAME)**

Remove sound from an element when it is clicked.

***

**removeMouseoverSound(ELEMENT NAME)**

Remove mouse over sound from an element.

***

**removeMouseoutSound(ELEMENT NAME)**

Remove a mouse out sound from an element.

***

**removeAllSound(ELEMENT NAME)**

Remove all sound from an element.

***

**removeOnClick(ELEMENT NAME)**

Remove all clickable events from an element.

***

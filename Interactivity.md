**mm-animationOnInComplete**

Used to chain Murjmation transitions.  When this element is finished it IN transition, then the **idOfElementToAnimate** will transition.

If both an in and out transition exist on the **idOfElementToAnimate** then this will cycle them, if only the IN transition exists, then this will loop it.

to transition more than one element, separate them with a ","

_NOTE_ - the **idOfElementToAnimate** must be set up with Murjmation transition to run

```sh

<div id="iconBlue" class="mm-element animin-fadeIn mm-animateIn"
mm-animationOnInComplete="idOfElementToAnimate">

<img src="assets/images/iconBlue.png" width="97" height="112" />
							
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

<img src="assets/images/iconBlue.png" width="97" height="112" />
							
</div>

```

***

**mm-onClickAnimateElement**

add a click function to a Murjmation element that will transition another.

to transition more than one element, separate them with a ","

```sh

<div id="iconBlue" class="mm-element animin-fadeIn mm-animateIn" mm-indelay="0.5" mm-duration="2"
mm-onClickAnimateElement="iconBlue">

<img src="assets/images/iconBlue.png" width="97" height="112" />
							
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

<img src="assets/images/iconBlue.png" width="97" height="112" />
							
</div>

```
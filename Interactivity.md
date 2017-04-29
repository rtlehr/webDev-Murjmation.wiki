**mm-animationOnInComplete**

Used to chain Murjmation transitions.  When this element is finished it IN transition, then the **idOfElementToAnimate** will transition.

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

_NOTE_ - the **idOfElementToAnimate** must be set up with Murjmation transition to run

```sh

<div id="iconBlue" class="mm-element animin-fadeIn mm-animateIn"
mm-animationOnInComplete="idOfElementToAnimate">

<img src="assets/images/iconBlue.png" width="97" height="112" />
							
</div>

```

***

**mm-onClickAnimateElement**

```sh

<div id="iconBlue" class="mm-element animin-fadeIn mm-animateIn" mm-indelay="0.5" mm-duration="2"
mm-onClickAnimateElement="iconBlue">

<img src="assets/images/iconBlue.png" width="97" height="112" />
							
</div>

```
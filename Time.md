

add a delay to the elements in and out transition

**mm-duration** (Page level)

controls the amount of time it takes for the page to move into its viewable spot

```sh

<div id="controlingNormalizeTime" class="page" mm-duration="timeInSeconds">

PAGE CODE

</div>

```

**timeInSeconds** {Number} - 1 = One second 

***

**mm-normalizeDuration** (Page Level)

page level class normalizes the time of the elements.

```sh

<div id="controlingNormalizeTime" class="page mm-normalizeDuration">

PAGE CODE

</div>
```

***

**mm-indelay**

```sh
<div id="divID" class="mm-element animin-slideInRight mm-animateIn"
mm-indelay="0.5">

     CONTENT

</div>
```

***

**mm-outdelay**

```sh
<div id="divID" class="mm-element animin-slideInRight mm-animateIn"
mm-outdelay="0.5">

     CONTENT

</div>
```

***

**mm-intimescale**

controls the amount of time it takes a Murjmation element to transition in

```sh

<div id="divID" class="mm-element animin-slideInRight mm-animateIn" 
     mm-induration="timeInSeconds">
							
     CONTENT

</div>

</div>

```

**timeInSeconds** {Number} - 1 = One second 

***

**mm-outtimescale**

controls the amount of time it takes a Murjmation element to transition out

```sh

<div id="divID" class="mm-element animin-slideInRight mm-animateIn" 
     mm-outduration="timeInSeconds">
							
     CONTENT

</div>

</div>

```

**timeInSeconds** {Number} - 1 = One second 

***
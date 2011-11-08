**Accurate for:**  
> $Revision: 166 $  
> $Date: Tue Mar 29 01:24:46 EDT 2011 $  

**Callbacks available:**

* pageAnimationStart
* pageAnimationEnd
* pageInserted

## pageAnimationStart ( ~ line num: 179 )

Called before the animation sequence has begun when loading a new page. Line num: ~179

Passed:  
`{ direction: BROWSE_DIRECTION }`

Where:  

* **BROWSE_DIRECTION** is '_in_' or '_out_';


## pageAnimationEnd
Called after the animation sequence has ended and a new page has loaded. Line num: ~254

Data passed:  
` { direction: BROWSE_DIRECTION, animation: ANIMATION } `  

Where:

* **BROWSE_DIRECTION** is either '_in_' or '_out_';  
* **ANIMATION** is a string representing the type of animations to use. Animation types are: 'slide','flip','slideup','swap','cube','pop','dissolve','fade','back' or blank for no transition animation.  



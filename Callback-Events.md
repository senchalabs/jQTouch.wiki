Bind events directly to the loading/unloading of views like this:

```
$('#myview').on('pageAnimationStart', function(e, data) {
    console.log(data.direction); // in or out
});
```

For example, check if a user just entered a page and its transition animation was finished (useful for starting AJAX calls when a page is displayed):

```
$('#myview').on('pageAnimationEnd', function(e, data) {
    if (data.direction == 'in') {
         doSomething();
    }
});
```

## pageAnimationStart && pageAnimationEnd

These functions are called before and after the animation sequence which navigates from one view to another.

Returns **data**

* **data.direction** '_in_' or '_out_';  
* **data.animation** is a string representing the type of animation being used, like slideleft (default), cuberight, fade, slideup, etc.

## pageInserted

Function called after a view is inserted into the DOM, typically via AJAX.

Returns **data**

* **data.node** is the DOM node that represents the new view.
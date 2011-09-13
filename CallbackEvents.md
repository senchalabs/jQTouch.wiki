<p><em>Built-in Triggers/Events in jQTouch including page animations and touch events.</em></p>

<p>Events must be added <em>after</em> document has loaded. For this, we use the jQuery <code>.ready()</code> method.</p>

<h3>Page Animations</h3>

<ul>
    <li><strong>pageAnimationStart</strong>, <code>{direction: _in/out_}</code></li>
    <li><strong>pageAnimationEnd</strong>, <code>{direction: _in/out_}</code></li>
</ul>

<pre>
    $(document).ready(function(e){
        $('#portfolio').bind('pageAnimationEnd', function(event, info){
            if (info.direction == 'in') loadWorks();
            $(this).data('referrer'); // return the link which triggered the animation, if possible
        })
    });
</pre>

<h3>Orientation Changes</h3>

<pre>
    $(function(){
        $('body').bind('turn', function(event, info){
              console.log(info.orientation); // landscape or profile
        });
        
    });
</pre>

<h3>Touch Events</h3>

<p>Touch events will only trigger on items which are initialized, either automatically via the <a href="https://github.com/senchalabs/jQTouch/wiki/InitOptions">initialization function</a> (<code>touchSelector: 'a, .touch', slideSelector: 'a.slide'</code>).</p>

<pre>
    $(function(){
        $('#swipeme').bind('swipe', function(event, info){
              console.log(info.direction);
        });
    });
</pre>

<p>You can also use the jQuery-style event shortcut, like:</p>

<pre>
    $(function(){
        $('#swipeme').swipe( function(event, info){
              console.log(info.direction);
        });
    });
</pre>

<p>Replace standard "click" events with jQTouch's custom tap events. These are automatically "live".</p>

<pre>
    $(function(){
        $('#tapme').tap( function(e){
              console.log('Tapped!');
        });
    });
</pre>

<p>Note that the custom events will only be available after jQTouch runs its document.ready callback, so you need to bind your events after that. One approach is to use $(document).bind('ready',...) which jQuery says will run after $(document).ready(...) callbacks. </p>
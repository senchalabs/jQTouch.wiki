<p><em>How to use built-in animations and make your own</em></p>

<h2>Animations</h2>

<p>By default, jQTouch comes with 8 page animations: (slideleft,slideright), slideup, dissolve, fade, (flipleft,flipright), pop, swapleft, and (cubeleft,cuberight). The links which cause these animations to occur can be customized via their corresponding initialization options (default values shown below):</p>

<ul>
    <li><strong>slideSelector:</strong> 'body > * > ul li a'</li>
    <li><strong>slideupSelector:</strong> '.slideup'</li>
    <li><strong>dissolveSelector:</strong> '.dissolve'</li>
    <li><strong>fadeSelector:</strong> '.fade'</li>
    <li><strong>flipSelector:</strong> '.flip'</li>
    <li><strong>popSelector:</strong> '.pop'</li>
    <li><strong>swapSelector:</strong> '.swap'</li>
    <li><strong>cubeSelector:</strong> '.cube'</li>
    <li><strong>backSelector:</strong> '.back, .cancel, .goback'</li>
</ul>
  
<h3>How Animations Work</h3>

<p>It is important to note that all animations are handled with CSS3 and classes. Each time the user navigates to a new page, two animations occur: The new page animating in and the old page animating out. The classes which are applied during an animation are:</p>

<ul>
    <li>&lt;div id=&quot;#oldpage&quot; class=&quot;_transitionname_ out&quot;&gt;</li>
    <li>&lt;div id=&quot;#newpage&quot; class=&quot;_transitionname_ in&quot;&gt;</li>
</ul>
  
<h3>Adding Custom Animations</h3>

<p>Adding your own animations is straight-forward. Just add the corresponding class definitions (using CSS3 keyframe animations), and add the animation with the corresponding public function. Here's an example of adding a custom "reveal" animation, where the new page slides in overtop of the old page.</p>

<pre>
<script>
    var jQT = new $.jQTouch();

    $(function(){
        jQT.addAnimation({
            name: 'reveal',
            selector: '.revealme'
        });
    });
</script>

<style>
    .reveal.in {
        -webkit-animation-name: dontmove;
        z-index: 0;
    }

    .reveal.out {
        -webkit-animation-name: revealout;
        z-index: 10;
    }

    .reveal.out.reverse {
        z-index: 0;
        -webkit-animation-name: dontmove;
    }

    .reveal.in.reverse {
        z-index: 10;
        -webkit-animation-name: revealin;
    }


    @-webkit-keyframes revealin {
        from { -webkit-transform: translateX(100%); }
        to { -webkit-transform: translateX(0); }
    }

    @-webkit-keyframes revealout {
        from { -webkit-transform: translateX(0); }
        to { -webkit-transform: translateX(100%); }
    }
</style>
</pre>

<p>You will note we're using a built-in animation "dontmove" on pages which are stationary during the transition. This is important, as it means an animation is still technically running on the object (so callback functions still work).</p>

<h3>Disabling Animations</h3>

<p>Passing <code>'useAnimations: false'</code> will disable all animations, swapping views instantly -- though still using the same selectors listed above.</p>
<p><em>A quick summary of changes between betas.</em></p>

<h2>Upgrading from beta 1 to beta 2</h2>

<p>First, <a href="http://github.com/senchalabs/jQTouch/archives/master" title="Secure source code hosting and collaborative development - GitHub">download the new code</a> and replace your <tt>jqtouch/</tt> and <tt>themes/</tt> directories. Then, take a quick peek at [[Animations]], [[PublicObject]], and [[Extensions]] to get a good overview of the new features.</p>

<p>Lastly, specific changes to existing features in the beta include:</p>

<ul>
    <li><tt>pageTransitionStart/pageTransitionEnd</tt> are now <tt>pageAnimationStart/pageAnimationEnd</tt></li>
    <li>A shortcut has been added for swipe events, so you can use the traditional jQuery-style: <tt>$('#myelement').swipe(fn);</tt></li>
    <li>jQTouch now ships by default with <tt>useFastTouch: true</tt>. If you want to use this feature and have any custom onclick events, you should replace them with tap - i.e. <tt>$('#myelement').tap(fn);</tt></li>
</ul>

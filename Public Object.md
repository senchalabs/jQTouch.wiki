<p><em>Manipulating jQTouch directly with Javascript</em></p>

<h2>Public Functions</h2>

<p>jQTouch returns a public object when initialized, which can be assigned to a variable (in this case, the variable name is "jQT"):</p>

<pre>
&lt;script>
    var jQT = new $.jQTouch();
&lt;/script>
</pre>

<p>This public variable has several functions which allow you to directly manipulate jQTouch via Javascript. It is recommended you call these function after the document.ready event. These public functions are:</p>

<h3>goTo( pageid: string, animation: string )</h3>

<p>Forces jQTouch to animate to a new page (pageid), with the listed animation.</p>

<p>Example: <tt>jQT.goTo('#newpage', 'flip');</tt></p>

<h3>goBack( to:object | n )</h3>

<p>Forces jQTouch to go back to a certain page in the history. You can pass a specific page ID, a number of pages (zero-index) to go back, a negative number will go back to the beginning of the history (-n is the first page in history) or nothing to go back one page. If the specified page can not be found, jQTouch will go back one page by default. Example:</p>

<pre>
jQT.goBack(); // Goes back 1 page in history
jQT.goBack(0); // Goes back 1 page in history
jQT.goBack(1); // Goes back 2 page in history
jQT.goBack(-1); // Goes back to the first page in history
jQT.goBack('#home'); // Goes to #home as long as it's in history
</pre>

<h3>addAnimation( animation:Object )</h3>

<p>Allows the author to dynamically add custom page animations. For more information, see [[Animations]].</p>

<p>Example:</p>

<pre>jQT.addAnimation({ name: 'reveal', selector: '.revealme' });</pre>
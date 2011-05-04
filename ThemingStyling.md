
<p><em>Using different styles within jQTouch.</em></p>

<h2>Core</h2>

<p>jQTouch requires one basic theme to make page transitions work which is very small and located in <code>css/jqtouch.css</code>. One could use just the core CSS file to build a completely custom UI.</p>

<h2>Themes</h2>

<p>Themes are additional CSS files which provide native-looking styles, mostly centered around the iPhone OS. Themes included are: Apple (looking like the iPhone), and jQT (custom style based on Apple, but darker, more universal looking).</p>

<h3>Classes and Structure</h3>

<p>Most importantly, jQTouch takes any direct descendent under the <code>&lt;body&gt;</code> and converts it into a full-screen panel that can be animated in/out. Typically, one uses a series of <code>&lt;div&gt;</code>s that make up your app's various screens, often with <code>&lt;ul&gt;</code>s within to represent list. A simple list menu looks like:</p>

<pre>
&lt;div id=&quot;demolist&quot;&gt;
    &lt;div class=&quot;toolbar&quot;&gt;
        &lt;h1&gt;Demo List&lt;/h1&gt;
        &lt;a class=&quot;back&quot; href=&quot;#&quot;&gt;Back&lt;/a&gt;
    &lt;/div&gt;
    &lt;h4&gt;Options&lt;/h4&gt;
    &lt;ul class=&quot;rounded&quot;&gt;
        &lt;li&gt;&lt;a href=&quot;#item1&quot;&gt;Item 1&lt;/a&gt;&lt;/li&gt;
        &lt;li&gt;&lt;a href=&quot;#item2&quot;&gt;Item 2&lt;/a&gt;&lt;/li&gt;
        &lt;li&gt;&lt;a href=&quot;#item3&quot;&gt;Item 3&lt;/a&gt;&lt;/li&gt;
    &lt;/ul&gt;
&lt;/div&gt;
</pre>

<p>Simple classes can be added to <code>&lt;ul&gt;</code> elements to change their style, such as:</p>

<ul>
    <li><strong>edgetoedge</strong></li>
    <li><strong>plastic</strong></li>
    <li><strong>metal</strong></li>
    <li><strong>form</strong></li>
</ul>

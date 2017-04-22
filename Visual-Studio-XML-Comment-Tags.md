<p>All public classes, methods and properties <strong>must</strong> be documented. In Visual Studio, when you type '///' on the line above the class, method, property or field, a summary tag will be automatically created and if there are any parameters, it will generate an outline for these also. See the examples below.</p>
<h2>Class example</h2>
<div style="color: black; background-color: white;">
<pre><span style="color: gray;">///</span> <span style="color: gray;">&lt;summary&gt;</span>
<span style="color: gray;">///</span><span style="color: green;"> Class that contains really useful methods for doing exactly what you want to do.</span>
<span style="color: gray;">///</span> <span style="color: gray;">&lt;/summary&gt;</span>
<span style="color: blue;">public</span> <span style="color: blue;">class</span> ReallyUsefulClass
</pre>
</div>
<h2>Method example</h2>
<div style="color: black; background-color: white;">
<pre><span style="color: gray;">///</span> <span style="color: gray;">&lt;summary&gt;</span>
<span style="color: gray;">///</span><span style="color: green;"> Method to perform a very important task</span>
<span style="color: gray;">///</span> <span style="color: gray;">&lt;/summary&gt;</span>
<span style="color: gray;">///</span> <span style="color: gray;">&lt;param name="FirstParameter"&gt;</span><span style="color: green;">the first parameter representing an important value&lt;/param&gt;</span>
<span style="color: gray;">///</span> <span style="color: gray;">&lt;param name="SecondParameter"&gt;</span><span style="color: green;">the second parameter also representing an important value&lt;/param&gt;</span>
<span style="color: gray;">///</span> <span style="color: gray;">&lt;returns&gt;</span><span style="color: green;">void&lt;/returns&gt;</span>
<span style="color: blue;">public</span> <span style="color: blue;">void</span> PerformImportantTask(<span style="color: blue;">int</span> FirstParameter, <span style="color: blue;">double</span> SecondParameter)
</pre>
</div>
<h2>Property example</h2>
<div style="color: black; background-color: white;">
<pre><span style="color: gray;">///</span> <span style="color: gray;">&lt;summary&gt;</span>
<span style="color: gray;">///</span><span style="color: green;"> Specifies if any of the settings have changed</span>
<span style="color: gray;">///</span> <span style="color: gray;">&lt;/summary&gt;</span>
<span style="color: gray;">///</span> <span style="color: gray;">&lt;value&gt;</span><span style="color: green;">The SettingsChanged property gets/sets the _settingsChanged data member.&lt;/value&gt;</span>
<span style="color: blue;">public</span> <span style="color: blue;">bool</span> SettingsChanged { <span style="color: blue;">get</span> { <span style="color: blue;">return</span> _settingsChanged; } <span style="color: blue;">set</span> { _settingsChanged = value; } }
</pre>
</div>
<h2>Recognized Tags</h2>
<p>The summary tag is the most important but below you will find a description of all tags and what they are used for.<br /> This is the Microsoft description of the tags: http://msdn.microsoft.com/en-us/library/5ast78ax(v=VS.100).aspx.</p>
<h3>summary</h3>
<p>This is the main tag for all documentation.<br /> Example:</p>
<div style="color: black; background-color: white;">
<pre><span style="color: gray;">///</span> <span style="color: gray;">&lt;summary&gt;</span>
<span style="color: gray;">///</span><span style="color: green;"> Class that contains really useful methods for doing exactly what you want to do.</span>
<span style="color: gray;">///</span> <span style="color: gray;">&lt;/summary&gt;</span>
</pre>
</div>
<h3>remarks</h3>
<p>The remarks tag is similar to the summary tag and should be used to make special notes about the item being documented.<br /> Example from the vts:</p>
<div style="color: black; background-color: white;">
<pre><span style="color: gray;">///</span> <span style="color: gray;">&lt;remarks&gt;</span><span style="color: green;">Warning - Setting this value also modifies Mus!&lt;/remarks&gt;</span>
</pre>
</div>
<h3>example, code, c</h3>
<p>These tags are for showing how to use the item by combining descriptions and code</p>
<div style="color: black; background-color: white;">
<pre><span style="color: gray;">///</span> <span style="color: gray;">&lt;example&gt;</span>
<span style="color: gray;">///</span> <span style="color: gray;">&lt;c&gt;</span><span style="color: green;">The c tag is like the code tag but is used for just one line of code&lt;/c&gt;</span>
<span style="color: gray;">///</span><span style="color: green;"> The example tag is where you mark the start of an example showing how to use the item - it can stand on it's own or be nested in the summary</span>
<span style="color: gray;">///</span> <span style="color: gray;">&lt;code&gt;</span>
<span style="color: gray;">///</span><span style="color: green;"> // the code tag defines a section of of text as code and is often used within the example tag like this</span>
<span style="color: gray;">///</span><span style="color: green;"> PerformImportantTask(myInteger, myDouble); </span>
<span style="color: gray;">///</span> <span style="color: gray;">&lt;/code&gt;</span>
<span style="color: gray;">///</span> <span style="color: gray;">&lt;/example&gt;</span>
</pre>
</div>
<h3>para</h3>
<p>The para tag is to define a new paragraph and has to be used within other comment tags (summary, remarks or example)<br /> Example:</p>
<div style="color: black; background-color: white;">
<pre><span style="color: gray;">///</span> <span style="color: gray;">&lt;summary&gt;</span> 
<span style="color: gray;">///</span> <span style="color: gray;">&lt;para&gt;</span><span style="color: green;">The para tag creates a new paragraph within a summary or remarks&lt;/para&gt;</span>
<span style="color: gray;">///</span> <span style="color: gray;">&lt;/summary&gt;</span>
</pre>
</div>
<h3>value</h3>
<p>The value tag lets you describe the value that a property represents.<br /> Example:</p>
<div style="color: black; background-color: white;">
<pre><span style="color: gray;">///</span> <span style="color: gray;">&lt;summary&gt;</span>
<span style="color: gray;">///</span><span style="color: green;"> The Name property represents the employee's name</span>
<span style="color: gray;">///</span> <span style="color: gray;">&lt;/summary&gt;</span>
<span style="color: gray;">///</span> <span style="color: gray;">&lt;value&gt;</span><span style="color: green;">The Name property gets/sets the _name data member.&lt;/value&gt;</span>
<span style="color: blue;">public</span> <span style="color: blue;">string</span> Name { <span style="color: blue;">get</span> { <span style="color: blue;">return</span> _name; } <span style="color: blue;">set</span> { _name = value; } }
</pre>
</div>
<h3>param, typeparam</h3>
<p>These tags are inserted automatically when you type '///' above the item being documented and will match the parameters in the code. They are not updated if the code changes so once they have been created, they must be updated manually. See paramref and typeparamref for examples.</p>
<h3>paramref, typeparamref</h3>
<p>The paramref and the typeparamref tags indicate that a word in the comments is a parameter.<br /> Example of param and paramref:</p>
<div style="color: black; background-color: white;">
<pre><span style="color: gray;">///</span> <span style="color: gray;">&lt;summary&gt;</span>
<span style="color: gray;">///</span><span style="color: green;"> The parameter &lt;paramref name="FirstParameter"/&gt; takes an integer</span>
<span style="color: gray;">///</span> <span style="color: gray;">&lt;/summary&gt;</span>
<span style="color: gray;">///</span> <span style="color: gray;">&lt;param name="FirstParam"&gt;</span><span style="color: green;">The first parameter that is defined&lt;/param&gt;</span>
<span style="color: blue;">public</span> <span style="color: blue;">void</span> myMethod(<span style="color: blue;">int</span> FirstParameter) 
</pre>
</div>
<p><br /> Example of typeparam and typeparamref:</p>
<div style="color: black; background-color: white;">
<pre><span style="color: gray;">///</span> <span style="color: gray;">&lt;summary&gt;</span>
<span style="color: gray;">///</span><span style="color: green;"> Creates a new array of arbitrary type &lt;typeparamref name="T"/&gt;</span>
<span style="color: gray;">///</span> <span style="color: gray;">&lt;/summary&gt;</span>
<span style="color: gray;">///</span> <span style="color: gray;">&lt;typeparam name="T"&gt;</span><span style="color: green;">The element type of the array&lt;/typeparam&gt;</span>
<span style="color: blue;">public</span> <span style="color: blue;">static</span> T[] mkArray&lt;T&gt;(<span style="color: blue;">int</span> n)
{
    <span style="color: blue;">return</span> <span style="color: blue;">new</span> T[n];
} 
</pre>
</div>
<h3>exception</h3>
<p>The exception tag references an exception that is available in the current compilation environment.<br /> Example:</p>
<div style="color: black; background-color: white;">
<pre><span style="color: gray;">///</span><span style="color: green;"> &lt;exception cref="System.Exception"&gt;This error is thrown when...&lt;/exception&gt;</span>
</pre>
</div>
<h3>list, listheader, item, term, description</h3>
<p>These tags are used to create lists (bullet, number or table) within other comment tags (summary, remarks or example)<br /> Example:</p>
<div style="color: black; background-color: white;">
<pre><span style="color: gray;">///</span> <span style="color: gray;">&lt;summary&gt;</span>
<span style="color: gray;">///</span> <span style="color: gray;">&lt;list type="table"&gt;</span>
<span style="color: gray;">///</span> <span style="color: gray;">&lt;listheader&gt;</span>
<span style="color: gray;">///</span> <span style="color: gray;">&lt;term&gt;</span><span style="color: green;">term&lt;/term&gt;</span>
<span style="color: gray;">///</span> <span style="color: gray;">&lt;description&gt;</span><span style="color: green;">description&lt;/description&gt;</span>
<span style="color: gray;">///</span> <span style="color: gray;">&lt;/listheader&gt;</span>
<span style="color: gray;">///</span> <span style="color: gray;">&lt;item&gt;</span>
<span style="color: gray;">///</span> <span style="color: gray;">&lt;term&gt;</span><span style="color: green;">term&lt;/term&gt;</span>
<span style="color: gray;">///</span> <span style="color: gray;">&lt;description&gt;</span><span style="color: green;">description&lt;/description&gt;</span>
<span style="color: gray;">///</span> <span style="color: gray;">&lt;/item&gt;</span>
<span style="color: gray;">///</span> <span style="color: gray;">&lt;/list&gt;</span>
<span style="color: gray;">///</span> <span style="color: gray;">&lt;/summary&gt;</span>
</pre>
</div>
<h3>include</h3>
<p>The include tag allows parts of an external XML document to be included in the comments. The attributes are file, which is the file to be included, path, which is the XPath statement to the comments to include.<br /> Example:</p>
<div style="color: black; background-color: white;">
<pre><span style="color: gray;">///</span><span style="color: green;"> &lt;include file='/XML/External/Documentation.XML' path='doc/members/member[@name="M:PopulateClassList"]'/&gt;</span>
</pre>
</div>
<h3>permission</h3>
<p>The permission tag lets you document the access of a member. This given code element cref must exist.<br /> Example:</p>
<div style="color: black; background-color: white;">
<pre><span style="color: gray;">///</span><span style="color: green;"> &lt;permission cref="System.Security.PermissionSet"&gt;Everybody can access this method&lt;/permission&gt;</span>
</pre>
</div>
<h3>see, seealso</h3>
<p>The see tag lets you specify a link from within the text. The seealso specifies text to appear in a See Also section.<br /> Examples:</p>
<div style="color: black; background-color: white;">
<pre><span style="color: gray;">///</span><span style="color: green;"> &lt;see cref="System.Console.WriteLine(System.String)"/&gt;</span>
<span style="color: gray;">///</span><span style="color: green;"> &lt;seealso cref="TestClass.Main"/&gt; </span>
</pre>
</div>
<h2>Special Characters</h2>
<p>The comments are formatted in XML so there are certain characters that cannot be used directly, like the angled brackets. see the list below for the special characters and how to insert them.<br /> &lt; use &amp;lt;<br /> &gt; use &amp;gt;<br /> &amp; use &amp;amp;<br /> ' use &amp;apos; (only need this if you are nesting text inside text that is already surrounded by single quotes)<br /> " use &amp;quot; (only need this if you are nesting text inside text that is already surrounded by quotes)</p>
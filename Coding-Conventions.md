<h1>Coding Conventions</h1>
<p>When contributing to the VTS please follow the coding conventions detailed below. Some of the initial development did not adhere to these guidelines but going forward, this will be the code style and structure.</p>
<h2>Naming Conventions</h2>
<h3>Definitions:</h3>
<ul>
<li><strong>Camel Case:</strong> Naming convention where the first letter of each word is capitalized with the exception of the first letter. Example: <strong>thisIsCamelCased</strong></li>
</ul>
<ul>
<li><strong>Pascal Case:</strong> Naming convention where the first letter of each work is capitalized including the first letter. Example: <strong>ThisIsPascalCased</strong></li>
</ul>
<ul>
<li><strong>Underscore Delimited:</strong> Naming convention that places underscores between the words and the first letter of each word can be capitalized. Example: <strong>This_Is_Underscore_Delimited</strong></li>
</ul>
<p><br /> These are the only naming conventions that should be used in the VTS and apply to different aspects of the code defined below.</p>
<ul>
<li><strong>Private fields</strong> should be prefixed with an underscore and camel cased (Note that at the start of the VTS development these fields were Pascal cased but going forward they will be camel cased).</li>
<li><strong>Member variables</strong>, <strong>parameters</strong> and <strong>local variables</strong> should be camel cased.</li>
<li><strong>properties</strong>, <strong>functions</strong>, <strong>events</strong>, <strong>classes</strong> and <strong>protected variables</strong> should be Pascal cased.</li>
<li><strong>Test methods</strong> should be underscore delimited.</li>
<li><strong>Interfaces</strong> should be prefixed with an 'I'.</li>
</ul>
<h2>Code Ordering</h2>
<p>Internal and external members should be grouped together in the source file and ordered as follows, <strong>Static</strong> should come before <strong>Instance</strong>:</p>
<ul>
<li>Events</li>
<li>Fields</li>
<li>Constructors</li>
<li>Properties</li>
<li>Public methods</li>
<li>Private methods</li>
</ul>
<p><br /> Note: Regions should only be used if the source file is large, comments should be used to group the members.</p>
<h2>Indenting</h2>
<p>Code should be indented with 4 space characters, if a tab character is used, make sure your source-code editor replaces tabs with 4 spaces.</p>
<h2>Braces</h2>
<p>An opening brace { should appear on the line after the start of a statement block and the code inside the brace should be indented 4 spaces. The closing brace } should be inline with the opening brace on it's own line.<br /> Example:</p>
<div style="color: black; background-color: white;">
<pre>    if (a == 10)
    {
        //set the value of b
        b = 15;
    }
    else
    {
        b = 25;
    }
</pre>
</div>
<p>Braces should be used even when there is only a single line of code to avoid later issues if more code is added.<br /> <br /> In cases where a statement can be on one line, braces can begin and end on the same line.<br /> Example:</p>
<div style="color: black; background-color: white;">
<pre>    string _myString
    public string MyString
    {
        get { return _myString; }
        set { _myString = value; }
    }
</pre>
</div>
<h2>Spacing</h2>
<p>Spacing improves the readability of the source-code, follow these guidlines for spacing:<br /> <br /> Use a space after the comma between arguments in a function</p>
<div style="color: black; background-color: white;">
<pre>    MyFunction(FirstParam, SecondParam, 10, 5);
</pre>
</div>
<p>Use a space after statements like <strong>if</strong>, <strong>while</strong>, <strong>for</strong> and <strong>foreach</strong></p>
<div style="color: black; background-color: white;">
<pre>    if (a == 10)
    {
        //set the value of b
        b = 15;
    }
</pre>
</div>
<p>Use a space before and after operators with the exception of ++ and --</p>
<div style="color: black; background-color: white;">
<pre>    for (i = 0; i &lt;= 10; i++)
    {
        Console.WriteLine(i);
    }
</pre>
</div>
<h2>Comments</h2>
<p>There are 2 types of comments in the code, XML comments and regular code comments. We use the XML comments to generate our <a href="http://www.virtualphotonics.org/Pages/Page/Item?slug=vp-documentation">programmer documentation</a>, <a href="/wikipage?title=XML%20Comments&amp;referringTitle=Coding%20Conventions">click here to see a description of the XML Comments</a>.<br /> <br /> The style for the code comments is two slashes // even for multi-line comments. Avoid using /* comments */</p>
<h2>File Organization</h2>
<p>There should be one public type per source file but this file can contain multiple internal classes. Source files should have the same name as the public class in the file. Directory names should follow the namespace of the class. <br /> <br /> The test projects should mirror the project they are testing in both structure and naming convention. There should be one test per class and it should be named the same as the class being tested and suffixed with the word Tests.<br /> <br /> Example:<br /> <strong>SolverFactory.cs</strong> is the name of the file for the public class SolverFactory<br /> <strong>SolverFactoryTests.cs</strong> is the name of the file containing the tests</p>
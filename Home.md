<h1>WindnTrees</h1>
<h2>CRUD=CRUD</h2>
<p>WindnTrees <a href="#">CRUDS</a> is a front-end <code>http</code> request, response and related content processing javascript library that integrates with <a href="#">Observers</a> to synchronize data between source and view objects. <a href="#">CRUDS</a> follow create, read, update and delete (CRUD) data extraction, editing, deletion and saving design pattern.</p>
<p><a href="#">CRUDS</a> utilize <a href="#">CRUDController</a> to extract content data from a data source or <a href="#">CRUDSource</a> and processes response with <a href="#">CRUDProcessor</a> to produce typed objects based on content type. <a href="#">Observers</a> take these typed objects and present them in their appropriate views. </p>
<p><a href="#">CRUDS</a> simplify the process of data extraction, processing and presentation.</p>
<h2>Components</h2>
<p><a href="#">CRUDS</a> front-end application is composed of following components:</p>
<ol class="contents">
<li>Views <span class="description">(HTML, Thymeleaf, ASP .NET, PHP, etc. )</span></li>
<li>Resources <span class="description">(Images, CSS etc.)</span></li>
<li>Contents <span class="description">(Objects, Entities, Concepts etc. )</span></li>
<li>Observers <span class="description">(ObjectObserver, ActivityObserver, SearchObserver, CRUDObserver, etc. )</span></li>
<li>CRUDS <span class="description">(ObjectView, NewView, EditView, SearchView, CRUDView,  etc. )</span></li>
</ol>

<p><a href="#">CRUDS</a> separates views, content and content processing functionalities. Users can extract and process data without the information of how its going to be presented by the view technology.</p>

<h3>Views</h3>
<p> Views are HTML pages produced either as a result of server side scripting language or just static pages served by the HTTP web server.</p>

<h3>Resources</h3>
<p>Resources are the views related documents, images, style sheets (css) etc.</p>

<h3>Contents</h3>
<p>Contents are the typed objects that may represent a real world object, concept, entities etc.</p>
        
<h3>CRUDS</h3>
<p>WindnTrees <a href="#">CRUDS</a> is a front-end http request, response and related content processing javascript library that integrates with Observers to synchronize data between source and view objects. </p>

<h2>CRUDS Application</h2>
<p>A CRUD application will consist of all or any of the following components.</p>
<ol class="contents">
<li><a href="#">CRUDSource</a></li>
<li><a href="#">CRUDController</a></li>
<li><a href="#">CRUDProcessor</a></li>
<li><a href="#">CRUDConsumer</a></li>
</ol>

<h2>CRUD=CRUD Architecture</h2>
<p>WindnTrees implements CRUD 2 CRUD application architecture where server side publish services in terms of CRUD controllers and the client side consumes those services using CRUD controllers.</p>

<pre>
[Server Side]
CRUDSource(s) --- CRUDController(s) -- CRUDProcessor(s) --- CRUDService(s)

              ||| data / objects / entities / concepts ||| 

[Client Side]
CRUDSource(s) --- CRUDController(s) -- CRUDProcessor(s) --- CRUDConsumer(s)

[CRUD=CRUD]
CRUD=CRUD=CRUD=CRUD
</pre>


<h3>CRUDSource</h3>
<p><a href="#">CRUDSource</a> is CRUD (create, read, update and delete) interface compliant source of data or information that can listen to CRUD requests and respond with appropriate data or information in specific format. If a <a href="#">CRUDSource</a> is extracting and processing information on behalf of other CRUDSource(s) then its both the <a href="#">CRUDSource</a> and <a href="#">CRUDConsumer</a> at the same time.</p>

<h3>CRUDController</h3>
<p><a href="#">CRUDController</a> component operates on top of a <a href="#">CRUDSource</a> and is responsible for data extraction and reporting to other components. Usually a <a href="#">CRUDController</a> deals with a <a href="#">CRUDSource</a> and a <a href="#">CRUDProcessor</a>.</p>

<h3>CRUDProcessor</h3>
<p><a href="#">CRUDProcessor</a> component operates on top of a <a href="#">CRUDController</a> and is responsible for data processing and reporting to other components. Usually a <a href="#">CRUDProcessor</a> deals with a <a href="#">CRUDController</a> and a <a href="#">CRUDSource</a> or a <a href="#">CRUDConsumer</a>.</p>

<h3>CRUDConsumer</h3>
<p><a href="#">CRUDConsumer</a> is a component that consumes data or information published by either <a href="#">CRUDController</a> or <a href="#">CRUDProcessor</a>. If <a href="#">CRUDConsumer</a> offers CRUD services to other components then consumer also forms a <a href="#">CRUDSource</a> of itself.</p>

<h2>Dependencies</h2>
<p><a href="#">CRUDS</a> is developed to be open and independent library, its functionality can be extended or customized for content extraction, processing and presentation.</p>
<p>This library depends upon <a href="https://jquery.com/">jQuery</a> for making AJAX calls to extract content and utilizes <a href="http://knockoutjs.com/">KnockoutJs</a> for presenting processed content.</p>
<p>The library expects server side content response presented in following JSON format :</p>
<pre>
{
      errors: [],
      contents: []
}
</pre>

<p>Where <em>errors</em> is a list or array of error objects composed of "Error Object or Field Name" and "Error Message" while <em>contents</em> is a list or array of returned response objects.</p>
<p>For further reading click <a href="#">here</a>.</p>
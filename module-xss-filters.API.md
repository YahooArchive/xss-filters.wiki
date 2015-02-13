<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](http://doctoc.herokuapp.com/)*

- [Module: xss-filters](#module-xss-filters)
  - [
xss-filters
](#xss-filters)
    - [Methods](#methods)
      - [inDoubleQuotedAttr(s) → {string}](#indoublequotedattrs-→-string)
      - [inHTMLComment(s) → {string}](#inhtmlcomments-→-string)
      - [inHTMLData(s) → {string}](#inhtmldatas-→-string)
      - [inSingleQuotedAttr(s) → {string}](#insinglequotedattrs-→-string)
      - [inUnQuotedAttr(s) → {string}](#inunquotedattrs-→-string)
      - [uriComponentInDoubleQuotedAttr(s) → {string}](#uricomponentindoublequotedattrs-→-string)
      - [uriComponentInHTMLComment(s) → {string}](#uricomponentinhtmlcomments-→-string)
      - [uriComponentInHTMLData(s) → {string}](#uricomponentinhtmldatas-→-string)
      - [uriComponentInSingleQuotedAttr(s) → {string}](#uricomponentinsinglequotedattrs-→-string)
      - [uriComponentInUnQuotedAttr(s) → {string}](#uricomponentinunquotedattrs-→-string)
      - [uriFragmentInDoubleQuotedAttr(s) → {string}](#urifragmentindoublequotedattrs-→-string)
      - [uriFragmentInHTMLComment()](#urifragmentinhtmlcomment)
      - [uriFragmentInHTMLData()](#urifragmentinhtmldata)
      - [uriFragmentInSingleQuotedAttr(s) → {string}](#urifragmentinsinglequotedattrs-→-string)
      - [uriFragmentInUnQuotedAttr(s) → {string}](#urifragmentinunquotedattrs-→-string)
      - [uriInDoubleQuotedAttr(s) → {string}](#uriindoublequotedattrs-→-string)
      - [uriInHTMLComment(s) → {string}](#uriinhtmlcomments-→-string)
      - [uriInHTMLData(s) → {string}](#uriinhtmldatas-→-string)
      - [uriInSingleQuotedAttr(s) → {string}](#uriinsinglequotedattrs-→-string)
      - [uriInUnQuotedAttr(s) → {string}](#uriinunquotedattrs-→-string)
      - [uriPathInDoubleQuotedAttr(s) → {string}](#uripathindoublequotedattrs-→-string)
      - [uriPathInHTMLComment(s) → {string}](#uripathinhtmlcomments-→-string)
      - [uriPathInHTMLData(s) → {string}](#uripathinhtmldatas-→-string)
      - [uriPathInSingleQuotedAttr(s) → {string}](#uripathinsinglequotedattrs-→-string)
      - [uriPathInUnQuotedAttr(s) → {string}](#uripathinunquotedattrs-→-string)
      - [uriQueryInDoubleQuotedAttr()](#uriqueryindoublequotedattr)
      - [uriQueryInHTMLComment()](#uriqueryinhtmlcomment)
      - [uriQueryInHTMLData()](#uriqueryinhtmldata)
      - [uriQueryInSingleQuotedAttr()](#uriqueryinsinglequotedattr)
      - [uriQueryInUnQuotedAttr()](#uriqueryinunquotedattr)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

<!-- GENERATED WITH WICKED. Don't edit this file directly, instead run wicked again to regenerate API docs -->
<div class="jsdoc-githubify">
<h1 class="page-title">Module: xss-filters</h1>
<section>
<header>
<h2>
xss-filters
</h2>
</header>
<article>
<div class="container-overview">
<div class="description"><p>Yahoo Secure XSS Filters - just sufficient output filtering to prevent XSS!</p></div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/yahoo/xss-filters/blob/master/xss-filters.js">xss-filters.js</a>
<span>, </span>
<a href="https://github.com/yahoo/xss-filters/blob/master/xss-filters.js#L52">lineno 52</a>
</li>
</ul></dd>
</dl>
</div>
<h3 class="subsection-title">Methods</h3>
<dl>
<dt>
<h4 class="name" id="inDoubleQuotedAttr"><span class="type-signature"></span>inDoubleQuotedAttr<span class="signature">(s)</span><span class="type-signature"> &rarr; {string}</span></h4>
</dt>
<dd>
<div class="description">
<p></p><p class="warning">Warning: This is NOT designed for any onX (e.g., onclick) attribtues!</p><p></p>
<p></p><p class="warning">Warning: If you're working on URI/components, use the more specific uri___InDoubleQuotedAttr filter </p>
This filter is to be placed in HTML Attribute Value (double-quoted) state to encode all single-quote characters into '&amp;&quot;'<p></p>
<ul>
<li><a href="https://html.spec.whatwg.org/multipage/syntax.html#attribute-value-(double-quoted)-state">HTML5 Attribute Value (Double-Quoted) State</a></li>
</ul>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>s</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>An untrusted user input</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/yahoo/xss-filters/blob/master/xss-filters.js">xss-filters.js</a>
<span>, </span>
<a href="https://github.com/yahoo/xss-filters/blob/master/xss-filters.js#L122">lineno 122</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>The string s with any single-quote characters encoded into '&amp;&quot;'.</p>
</div>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">string</span>
</dd>
</dl>
<h5>Example</h5>
<pre class="prettyprint"><code>// output context to be applied by this filter.
&lt;input name="firstname" value="{{inDoubleQuotedAttr(firstname)}}" /></code></pre>
</dd>
<dt>
<h4 class="name" id="inHTMLComment"><span class="type-signature"></span>inHTMLComment<span class="signature">(s)</span><span class="type-signature"> &rarr; {string}</span></h4>
</dt>
<dd>
<div class="description">
<p>This filter is to be placed in HTML Comment context to disable any attempts in closing the html comment state</p>
<p>Notice: --&gt; and --!&gt; are the syntaxes to close html comment state, while string that ends with -, --, or --! will also enable state closing if the variable is extenally suffixed with -&gt; or &gt;.
']&gt;' and string that ends with ']' are changed to '] &gt;' and '] ' to disable Internet Explorer conditional comments, which are actually not part of the HTML 5 standard.</p>
<ul>
<li><a href="https://html.spec.whatwg.org/multipage/syntax.html#comment-state">HTML5 Comment State</a></li>
<li><a href="http://msdn.microsoft.com/en-us/library/ms537512%28v=vs.85%29.aspx">Conditional Comments in Internet Explorer</a></li>
</ul>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>s</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>An untrusted user input</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/yahoo/xss-filters/blob/master/xss-filters.js">xss-filters.js</a>
<span>, </span>
<a href="https://github.com/yahoo/xss-filters/blob/master/xss-filters.js#L77">lineno 77</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>The string s with '--&gt;', '--!&gt;', ']&gt;' respectively replaced with '-- &gt;', '--! &gt;', '] &gt;'. In addition, a space is appened to those string s that ends with '-', '--', '--!', and ']'.</p>
</div>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">string</span>
</dd>
</dl>
<h5>Example</h5>
<pre class="prettyprint"><code>// output context to be applied by this filter.
&lt;!-- {{inHTMLComment(html_comment)}} --></code></pre>
</dd>
<dt>
<h4 class="name" id="inHTMLData"><span class="type-signature"></span>inHTMLData<span class="signature">(s)</span><span class="type-signature"> &rarr; {string}</span></h4>
</dt>
<dd>
<div class="description">
<p>This filter is to be placed in HTML Data context to encode all '&lt;' characters into '&amp;lt;'</p>
<ul>
<li><a href="https://html.spec.whatwg.org/multipage/syntax.html#data-state">HTML5 Data State</a></li>
</ul>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>s</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>An untrusted user input</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/yahoo/xss-filters/blob/master/xss-filters.js">xss-filters.js</a>
<span>, </span>
<a href="https://github.com/yahoo/xss-filters/blob/master/xss-filters.js#L57">lineno 57</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>The string s with '&lt;' encoded as '&amp;lt;'</p>
</div>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">string</span>
</dd>
</dl>
<h5>Example</h5>
<pre class="prettyprint"><code>// output context to be applied by this filter.
&lt;textarea>{{inHTMLData(html_data)}}&lt;/textarea></code></pre>
</dd>
<dt>
<h4 class="name" id="inSingleQuotedAttr"><span class="type-signature"></span>inSingleQuotedAttr<span class="signature">(s)</span><span class="type-signature"> &rarr; {string}</span></h4>
</dt>
<dd>
<div class="description">
<p></p><p class="warning">Warning: This is NOT designed for any onX (e.g., onclick) attribtues!</p><p></p>
<p></p><p class="warning">Warning: If you're working on URI/components, use the more specific uri___InSingleQuotedAttr filter </p>
This filter is to be placed in HTML Attribute Value (single-quoted) state to encode all single-quote characters into '&amp;''<p></p>
<ul>
<li><a href="https://html.spec.whatwg.org/multipage/syntax.html#attribute-value-(single-quoted)-state">HTML5 Attribute Value (Single-Quoted) State</a></li>
</ul>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>s</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>An untrusted user input</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/yahoo/xss-filters/blob/master/xss-filters.js">xss-filters.js</a>
<span>, </span>
<a href="https://github.com/yahoo/xss-filters/blob/master/xss-filters.js#L100">lineno 100</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>The string s with any single-quote characters encoded into '&amp;''.</p>
</div>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">string</span>
</dd>
</dl>
<h5>Example</h5>
<pre class="prettyprint"><code>// output context to be applied by this filter.
&lt;input name='firstname' value='{{inSingleQuotedAttr(firstname)}}' /></code></pre>
</dd>
<dt>
<h4 class="name" id="inUnQuotedAttr"><span class="type-signature"></span>inUnQuotedAttr<span class="signature">(s)</span><span class="type-signature"> &rarr; {string}</span></h4>
</dt>
<dd>
<div class="description">
<p></p><p class="warning">Warning: This is NOT designed for any onX (e.g., onclick) attribtues!</p><p></p>
<p></p><p class="warning">Warning: If you're working on URI/components, use the more specific uri___InUnQuotedAttr filter </p>
This filter is to be placed in HTML Attribute Value (unquoted) state to encode tab, LF, FF, space, and '&gt;' into their equivalent HTML entity representations.<p></p>
<ul>
<li><a href="https://html.spec.whatwg.org/multipage/syntax.html#attribute-value-(unquoted)-state">HTML5 Attribute Value (Unquoted) State</a></li>
</ul>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>s</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>An untrusted user input</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/yahoo/xss-filters/blob/master/xss-filters.js">xss-filters.js</a>
<span>, </span>
<a href="https://github.com/yahoo/xss-filters/blob/master/xss-filters.js#L144">lineno 144</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>The string s with any tab, LF, FF, space, and '&gt;' encoded.</p>
</div>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">string</span>
</dd>
</dl>
<h5>Example</h5>
<pre class="prettyprint"><code>// output context to be applied by this filter.
&lt;input name="firstname" value={{inUnQuotedAttr(firstname)}} /></code></pre>
</dd>
<dt>
<h4 class="name" id="uriComponentInDoubleQuotedAttr"><span class="type-signature"></span>uriComponentInDoubleQuotedAttr<span class="signature">(s)</span><span class="type-signature"> &rarr; {string}</span></h4>
</dt>
<dd>
<div class="description">
<p>This filter is to be placed in HTML Attribute Value (double-quoted) state for a URI Component.<br>
The correct order of encoders is thus: first window.encodeURIComponent(), then inDoubleQuotedAttr()</p>
<ul>
<li><a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/encodeURIComponent">encodeURIComponent | MDN</a></li>
<li><a href="http://tools.ietf.org/html/rfc3986">RFC 3986</a></li>
<li><a href="https://html.spec.whatwg.org/multipage/syntax.html#attribute-value-(double-quoted)-state">HTML5 Attribute Value (Double-Quoted) State</a></li>
</ul>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>s</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>An untrusted user input, supposedly a URI Component</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/yahoo/xss-filters/blob/master/xss-filters.js">xss-filters.js</a>
<span>, </span>
<a href="https://github.com/yahoo/xss-filters/blob/master/xss-filters.js#L504">lineno 504</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>The string s encoded first by window.encodeURIComponent(), then inDoubleQuotedAttr()</p>
</div>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">string</span>
</dd>
</dl>
<h5>Example</h5>
<pre class="prettyprint"><code>// output context to be applied by this filter.
&lt;a href="http://example.com/?q={{uriComponentInDoubleQuotedAttr(uri_component)}}">link&lt;/a></code></pre>
</dd>
<dt>
<h4 class="name" id="uriComponentInHTMLComment"><span class="type-signature"></span>uriComponentInHTMLComment<span class="signature">(s)</span><span class="type-signature"> &rarr; {string}</span></h4>
</dt>
<dd>
<div class="description">
<p>This filter is to be placed in HTML Comment state for a URI Component.</p>
<ul>
<li><a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/encodeURIComponent">encodeURIComponent | MDN</a></li>
<li><a href="http://tools.ietf.org/html/rfc3986">RFC 3986</a></li>
<li><a href="https://html.spec.whatwg.org/multipage/syntax.html#data-state">HTML5 Data State</a></li>
<li><a href="https://html.spec.whatwg.org/multipage/syntax.html#comment-state">HTML5 Comment State</a></li>
</ul>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>s</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>An untrusted user input, supposedly a URI Component</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/yahoo/xss-filters/blob/master/xss-filters.js">xss-filters.js</a>
<span>, </span>
<a href="https://github.com/yahoo/xss-filters/blob/master/xss-filters.js#L583">lineno 583</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>The string s encoded by window.encodeURIComponent(), and finally inHTMLComment()</p>
</div>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">string</span>
</dd>
</dl>
<h5>Example</h5>
<pre class="prettyprint"><code>// output context to be applied by this filter.
&lt;!-- http://example.com/?q={{uriComponentInHTMLComment(uri_component)}} -->
&lt;!-- http://example.com/#{{uriComponentInHTMLComment(uri_fragment)}} --></code></pre>
</dd>
<dt>
<h4 class="name" id="uriComponentInHTMLData"><span class="type-signature"></span>uriComponentInHTMLData<span class="signature">(s)</span><span class="type-signature"> &rarr; {string}</span></h4>
</dt>
<dd>
<div class="description">
<p>This filter is to be placed in HTML Data state for a URI Component.</p>
<p>Notice: The actual implmentation skips inHTMLData(), since '&lt;' is already encoded as '%3C' by encodeURIComponent().</p>
<ul>
<li><a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/encodeURIComponent">encodeURIComponent | MDN</a></li>
<li><a href="http://tools.ietf.org/html/rfc3986">RFC 3986</a></li>
<li><a href="https://html.spec.whatwg.org/multipage/syntax.html#data-state">HTML5 Data State</a></li>
</ul>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>s</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>An untrusted user input, supposedly a URI Component</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/yahoo/xss-filters/blob/master/xss-filters.js">xss-filters.js</a>
<span>, </span>
<a href="https://github.com/yahoo/xss-filters/blob/master/xss-filters.js#L557">lineno 557</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>The string s encoded by window.encodeURIComponent() and then inHTMLData()</p>
</div>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">string</span>
</dd>
</dl>
<h5>Example</h5>
<pre class="prettyprint"><code>// output context to be applied by this filter.
&lt;a href="http://example.com/">http://example.com/?q={{uriComponentInHTMLData(uri_component)}}&lt;/a>
&lt;a href="http://example.com/">http://example.com/#{{uriComponentInHTMLData(uri_fragment)}}&lt;/a></code></pre>
</dd>
<dt>
<h4 class="name" id="uriComponentInSingleQuotedAttr"><span class="type-signature"></span>uriComponentInSingleQuotedAttr<span class="signature">(s)</span><span class="type-signature"> &rarr; {string}</span></h4>
</dt>
<dd>
<div class="description">
<p>This filter is to be placed in HTML Attribute Value (single-quoted) state for a URI Component.<br>
The correct order of encoders is thus: first window.encodeURIComponent(), then inSingleQuotedAttr()</p>
<ul>
<li><a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/encodeURIComponent">encodeURIComponent | MDN</a></li>
<li><a href="http://tools.ietf.org/html/rfc3986">RFC 3986</a></li>
<li><a href="https://html.spec.whatwg.org/multipage/syntax.html#attribute-value-(single-quoted)-state">HTML5 Attribute Value (Single-Quoted) State</a></li>
</ul>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>s</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>An untrusted user input, supposedly a URI Component</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/yahoo/xss-filters/blob/master/xss-filters.js">xss-filters.js</a>
<span>, </span>
<a href="https://github.com/yahoo/xss-filters/blob/master/xss-filters.js#L478">lineno 478</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>The string s encoded first by window.encodeURIComponent(), then inSingleQuotedAttr()</p>
</div>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">string</span>
</dd>
</dl>
<h5>Example</h5>
<pre class="prettyprint"><code>// output context to be applied by this filter.
&lt;a href='http://example.com/?q={{uriComponentInSingleQuotedAttr(uri_component)}}'>link&lt;/a></code></pre>
</dd>
<dt>
<h4 class="name" id="uriComponentInUnQuotedAttr"><span class="type-signature"></span>uriComponentInUnQuotedAttr<span class="signature">(s)</span><span class="type-signature"> &rarr; {string}</span></h4>
</dt>
<dd>
<div class="description">
<p>This filter is to be placed in HTML Attribute Value (unquoted) state for a URI Component.<br>
The correct order of encoders is thus: first the built-in encodeURIComponent(), then inUnQuotedAttr()</p>
<ul>
<li><a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/encodeURIComponent">encodeURIComponent | MDN</a></li>
<li><a href="http://tools.ietf.org/html/rfc3986">RFC 3986</a></li>
<li><a href="https://html.spec.whatwg.org/multipage/syntax.html#attribute-value-(unquoted)-state">HTML5 Attribute Value (Unquoted) State</a></li>
</ul>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>s</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>An untrusted user input, supposedly a URI Component</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/yahoo/xss-filters/blob/master/xss-filters.js">xss-filters.js</a>
<span>, </span>
<a href="https://github.com/yahoo/xss-filters/blob/master/xss-filters.js#L531">lineno 531</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>The string s encoded first by window.encodeURIComponent(), then inUnQuotedAttr()</p>
</div>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">string</span>
</dd>
</dl>
<h5>Example</h5>
<pre class="prettyprint"><code>// output context to be applied by this filter.
&lt;a href=http://example.com/?q={{uriComponentInUnQuotedAttr(uri_component)}}>link&lt;/a></code></pre>
</dd>
<dt>
<h4 class="name" id="uriFragmentInDoubleQuotedAttr"><span class="type-signature"></span>uriFragmentInDoubleQuotedAttr<span class="signature">(s)</span><span class="type-signature"> &rarr; {string}</span></h4>
</dt>
<dd>
<div class="description">
<p>This filter is to be placed in HTML Attribute Value (double-quoted) state for a URI Fragment.<br>
The correct order of encoders is thus: first window.encodeURIComponent(), then inDoubleQuotedAttr(), and finally prefix the resulted string with 'x-' if it begins with 'javascript:' or 'vbscript:' that could possibly lead to script execution</p>
<ul>
<li><a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/encodeURIComponent">encodeURIComponent | MDN</a></li>
<li><a href="http://tools.ietf.org/html/rfc3986">RFC 3986</a></li>
<li><a href="https://html.spec.whatwg.org/multipage/syntax.html#attribute-value-(double-quoted)-state">HTML5 Attribute Value (Double-Quoted) State</a></li>
</ul>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>s</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>An untrusted user input, supposedly a URI Fragment</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/yahoo/xss-filters/blob/master/xss-filters.js">xss-filters.js</a>
<span>, </span>
<a href="https://github.com/yahoo/xss-filters/blob/master/xss-filters.js#L636">lineno 636</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>The string s encoded first by window.encodeURIComponent(), then inDoubleQuotedAttr(), and finally prefix the resulted string with 'x-' if it begins with 'javascript:' or 'vbscript:' that could possibly lead to script execution</p>
</div>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">string</span>
</dd>
</dl>
<h5>Example</h5>
<pre class="prettyprint"><code>// output context to be applied by this filter.
&lt;a href="http://example.com/#{{uriFragmentInDoubleQuotedAttr(uri_fragment)}}">link&lt;/a></code></pre>
</dd>
<dt>
<h4 class="name" id="uriFragmentInHTMLComment"><span class="type-signature"></span>uriFragmentInHTMLComment<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>This is an alias of <a href="module-xss-filters.html#uriComponentInHTMLComment">module:xss-filters#uriComponentInHTMLComment</a></p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/yahoo/xss-filters/blob/master/xss-filters.js">xss-filters.js</a>
<span>, </span>
<a href="https://github.com/yahoo/xss-filters/blob/master/xss-filters.js#L697">lineno 697</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="uriFragmentInHTMLData"><span class="type-signature"></span>uriFragmentInHTMLData<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>This is an alias of <a href="module-xss-filters.html#uriComponentInHTMLData">module:xss-filters#uriComponentInHTMLData</a></p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/yahoo/xss-filters/blob/master/xss-filters.js">xss-filters.js</a>
<span>, </span>
<a href="https://github.com/yahoo/xss-filters/blob/master/xss-filters.js#L689">lineno 689</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="uriFragmentInSingleQuotedAttr"><span class="type-signature"></span>uriFragmentInSingleQuotedAttr<span class="signature">(s)</span><span class="type-signature"> &rarr; {string}</span></h4>
</dt>
<dd>
<div class="description">
<p>This filter is to be placed in HTML Attribute Value (single-quoted) state for a URI Fragment.<br>
The correct order of encoders is thus: first window.encodeURIComponent(), then inSingleQuotedAttr(), and finally prefix the resulted string with 'x-' if it begins with 'javascript:' or 'vbscript:' that could possibly lead to script execution</p>
<ul>
<li><a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/encodeURIComponent">encodeURIComponent | MDN</a></li>
<li><a href="http://tools.ietf.org/html/rfc3986">RFC 3986</a></li>
<li><a href="https://html.spec.whatwg.org/multipage/syntax.html#attribute-value-(single-quoted)-state">HTML5 Attribute Value (Single-Quoted) State</a></li>
</ul>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>s</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>An untrusted user input, supposedly a URI Fragment</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/yahoo/xss-filters/blob/master/xss-filters.js">xss-filters.js</a>
<span>, </span>
<a href="https://github.com/yahoo/xss-filters/blob/master/xss-filters.js#L610">lineno 610</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>The string s encoded first by window.encodeURIComponent(), then inSingleQuotedAttr(), and finally prefix the resulted string with 'x-' if it begins with 'javascript:' or 'vbscript:' that could possibly lead to script execution</p>
</div>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">string</span>
</dd>
</dl>
<h5>Example</h5>
<pre class="prettyprint"><code>// output context to be applied by this filter.
&lt;a href='http://example.com/#{{uriFragmentInSingleQuotedAttr(uri_fragment)}}'>link&lt;/a></code></pre>
</dd>
<dt>
<h4 class="name" id="uriFragmentInUnQuotedAttr"><span class="type-signature"></span>uriFragmentInUnQuotedAttr<span class="signature">(s)</span><span class="type-signature"> &rarr; {string}</span></h4>
</dt>
<dd>
<div class="description">
<p>This filter is to be placed in HTML Attribute Value (unquoted) state for a URI Fragment.<br>
The correct order of encoders is thus: first the built-in encodeURIComponent(), then inUnQuotedAttr(), and finally prefix the resulted string with 'x-' if it begins with 'javascript:' or 'vbscript:' that could possibly lead to script execution</p>
<ul>
<li><a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/encodeURIComponent">encodeURIComponent | MDN</a></li>
<li><a href="http://tools.ietf.org/html/rfc3986">RFC 3986</a></li>
<li><a href="https://html.spec.whatwg.org/multipage/syntax.html#attribute-value-(unquoted)-state">HTML5 Attribute Value (Unquoted) State</a></li>
</ul>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>s</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>An untrusted user input, supposedly a URI Fragment</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/yahoo/xss-filters/blob/master/xss-filters.js">xss-filters.js</a>
<span>, </span>
<a href="https://github.com/yahoo/xss-filters/blob/master/xss-filters.js#L663">lineno 663</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>The string s encoded first by window.encodeURIComponent(), then inUnQuotedAttr(), and finally prefix the resulted string with 'x-' if it begins with 'javascript:' or 'vbscript:' that could possibly lead to script execution</p>
</div>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">string</span>
</dd>
</dl>
<h5>Example</h5>
<pre class="prettyprint"><code>// output context to be applied by this filter.
&lt;a href=http://example.com/#{{uriFragmentInUnQuotedAttr(uri_fragment)}}>link&lt;/a></code></pre>
</dd>
<dt>
<h4 class="name" id="uriInDoubleQuotedAttr"><span class="type-signature"></span>uriInDoubleQuotedAttr<span class="signature">(s)</span><span class="type-signature"> &rarr; {string}</span></h4>
</dt>
<dd>
<div class="description">
<p>This filter is to be placed in HTML Attribute Value (double-quoted) state for an <strong>absolute</strong> URI.<br>
The correct order of encoders is thus: first window.encodeURI(), then inDoubleQuotedAttr(), and finally prefix the resulted string with 'x-' if it begins with 'javascript:' or 'vbscript:' that could possibly lead to script execution</p>
<p>Notice: This filter is IPv6 friendly by not encoding '[' and ']'.</p>
<ul>
<li><a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/encodeURI">encodeURI | MDN</a></li>
<li><a href="http://tools.ietf.org/html/rfc3986">RFC 3986</a></li>
<li><a href="https://html.spec.whatwg.org/multipage/syntax.html#attribute-value-(double-quoted)-state">HTML5 Attribute Value (Double-Quoted) State</a></li>
</ul>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>s</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>An untrusted user input, supposedly an <strong>absolute</strong> URI</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/yahoo/xss-filters/blob/master/xss-filters.js">xss-filters.js</a>
<span>, </span>
<a href="https://github.com/yahoo/xss-filters/blob/master/xss-filters.js#L194">lineno 194</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>The string s encoded first by window.encodeURI(), then inDoubleQuotedAttr(), and finally prefix the resulted string with 'x-' if it begins with 'javascript:' or 'vbscript:' that could possibly lead to script execution</p>
</div>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">string</span>
</dd>
</dl>
<h5>Example</h5>
<pre class="prettyprint"><code>// output context to be applied by this filter.
&lt;a href="{{uriInDoubleQuotedAttr(full_uri)}}">link&lt;/a></code></pre>
</dd>
<dt>
<h4 class="name" id="uriInHTMLComment"><span class="type-signature"></span>uriInHTMLComment<span class="signature">(s)</span><span class="type-signature"> &rarr; {string}</span></h4>
</dt>
<dd>
<div class="description">
<p>This filter is to be placed in HTML Comment state for an <strong>absolute</strong> URI.</p>
<p>Notice: This filter is IPv6 friendly by not encoding '[' and ']'.</p>
<ul>
<li><a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/encodeURI">encodeURI | MDN</a></li>
<li><a href="http://tools.ietf.org/html/rfc3986">RFC 3986</a></li>
<li><a href="https://html.spec.whatwg.org/multipage/syntax.html#data-state">HTML5 Data State</a></li>
<li><a href="https://html.spec.whatwg.org/multipage/syntax.html#comment-state">HTML5 Comment State</a></li>
</ul>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>s</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>An untrusted user input, supposedly an <strong>absolute</strong> URI</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/yahoo/xss-filters/blob/master/xss-filters.js">xss-filters.js</a>
<span>, </span>
<a href="https://github.com/yahoo/xss-filters/blob/master/xss-filters.js#L275">lineno 275</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>The string s encoded by window.encodeURI(), and finally inHTMLComment()</p>
</div>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">string</span>
</dd>
</dl>
<h5>Example</h5>
<pre class="prettyprint"><code>// output context to be applied by this filter.
&lt;!-- {{uriInHTMLComment(full_uri)}} --></code></pre>
</dd>
<dt>
<h4 class="name" id="uriInHTMLData"><span class="type-signature"></span>uriInHTMLData<span class="signature">(s)</span><span class="type-signature"> &rarr; {string}</span></h4>
</dt>
<dd>
<div class="description">
<p>This filter is to be placed in HTML Data state for an <strong>absolute</strong> URI.</p>
<p>Notice: The actual implmentation skips inHTMLData(), since '&lt;' is already encoded as '%3C' by encodeURI().</p>
<p>Notice: This filter is IPv6 friendly by not encoding '[' and ']'.</p>
<ul>
<li><a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/encodeURI">encodeURI | MDN</a></li>
<li><a href="http://tools.ietf.org/html/rfc3986">RFC 3986</a></li>
<li><a href="https://html.spec.whatwg.org/multipage/syntax.html#data-state">HTML5 Data State</a></li>
</ul>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>s</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>An untrusted user input, supposedly an <strong>absolute</strong> URI</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/yahoo/xss-filters/blob/master/xss-filters.js">xss-filters.js</a>
<span>, </span>
<a href="https://github.com/yahoo/xss-filters/blob/master/xss-filters.js#L249">lineno 249</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>The string s encoded by window.encodeURI() and then inHTMLData()</p>
</div>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">string</span>
</dd>
</dl>
<h5>Example</h5>
<pre class="prettyprint"><code>// output context to be applied by this filter.
&lt;a href="/somewhere">{{uriInHTMLData(full_uri)}}&lt;/a></code></pre>
</dd>
<dt>
<h4 class="name" id="uriInSingleQuotedAttr"><span class="type-signature"></span>uriInSingleQuotedAttr<span class="signature">(s)</span><span class="type-signature"> &rarr; {string}</span></h4>
</dt>
<dd>
<div class="description">
<p>This filter is to be placed in HTML Attribute Value (single-quoted) state for an <strong>absolute</strong> URI.<br>
The correct order of encoders is thus: first window.encodeURI(), then inSingleQuotedAttr(), and finally prefix the resulted string with 'x-' if it begins with 'javascript:' or 'vbscript:' that could possibly lead to script execution</p>
<p>Notice: This filter is IPv6 friendly by not encoding '[' and ']'.</p>
<ul>
<li><a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/encodeURI">encodeURI | MDN</a></li>
<li><a href="http://tools.ietf.org/html/rfc3986">RFC 3986</a></li>
<li><a href="https://html.spec.whatwg.org/multipage/syntax.html#attribute-value-(single-quoted)-state">HTML5 Attribute Value (Single-Quoted) State</a></li>
</ul>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>s</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>An untrusted user input, supposedly an <strong>absolute</strong> URI</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/yahoo/xss-filters/blob/master/xss-filters.js">xss-filters.js</a>
<span>, </span>
<a href="https://github.com/yahoo/xss-filters/blob/master/xss-filters.js#L167">lineno 167</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>The string s encoded first by window.encodeURI(), then inSingleQuotedAttr(), and finally prefix the resulted string with 'x-' if it begins with 'javascript:' or 'vbscript:' that could possibly lead to script execution</p>
</div>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">string</span>
</dd>
</dl>
<h5>Example</h5>
<pre class="prettyprint"><code>// output context to be applied by this filter.
&lt;a href='{{uriInSingleQuotedAttr(full_uri)}}'>link&lt;/a></code></pre>
</dd>
<dt>
<h4 class="name" id="uriInUnQuotedAttr"><span class="type-signature"></span>uriInUnQuotedAttr<span class="signature">(s)</span><span class="type-signature"> &rarr; {string}</span></h4>
</dt>
<dd>
<div class="description">
<p>This filter is to be placed in HTML Attribute Value (unquoted) state for an <strong>absolute</strong> URI.<br>
The correct order of encoders is thus: first the built-in encodeURI(), then inUnQuotedAttr(), and finally prefix the resulted string with 'x-' if it begins with 'javascript:' or 'vbscript:' that could possibly lead to script execution</p>
<p>Notice: This filter is IPv6 friendly by not encoding '[' and ']'.</p>
<ul>
<li><a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/encodeURI">encodeURI | MDN</a></li>
<li><a href="http://tools.ietf.org/html/rfc3986">RFC 3986</a></li>
<li><a href="https://html.spec.whatwg.org/multipage/syntax.html#attribute-value-(unquoted)-state">HTML5 Attribute Value (Unquoted) State</a></li>
</ul>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>s</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>An untrusted user input, supposedly an <strong>absolute</strong> URI</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/yahoo/xss-filters/blob/master/xss-filters.js">xss-filters.js</a>
<span>, </span>
<a href="https://github.com/yahoo/xss-filters/blob/master/xss-filters.js#L222">lineno 222</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>The string s encoded first by window.encodeURI(), then inUnQuotedAttr(), and finally prefix the resulted string with 'x-' if it begins with 'javascript:' or 'vbscript:' that could possibly lead to script execution</p>
</div>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">string</span>
</dd>
</dl>
<h5>Example</h5>
<pre class="prettyprint"><code>// output context to be applied by this filter.
&lt;a href={{uriInUnQuotedAttr(full_uri)}}>link&lt;/a></code></pre>
</dd>
<dt>
<h4 class="name" id="uriPathInDoubleQuotedAttr"><span class="type-signature"></span>uriPathInDoubleQuotedAttr<span class="signature">(s)</span><span class="type-signature"> &rarr; {string}</span></h4>
</dt>
<dd>
<div class="description">
<p>This filter is to be placed in HTML Attribute Value (double-quoted) state for a URI Path/Query or relative URI.<br>
The correct order of encoders is thus: first window.encodeURI(), then inDoubleQuotedAttr(), and finally prefix the resulted string with 'x-' if it begins with 'javascript:' or 'vbscript:' that could possibly lead to script execution</p>
<ul>
<li><a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/encodeURI">encodeURI | MDN</a></li>
<li><a href="http://tools.ietf.org/html/rfc3986">RFC 3986</a></li>
<li><a href="https://html.spec.whatwg.org/multipage/syntax.html#attribute-value-(double-quoted)-state">HTML5 Attribute Value (Double-Quoted) State</a></li>
</ul>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>s</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>An untrusted user input, supposedly a URI Path/Query or relative URI</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/yahoo/xss-filters/blob/master/xss-filters.js">xss-filters.js</a>
<span>, </span>
<a href="https://github.com/yahoo/xss-filters/blob/master/xss-filters.js#L331">lineno 331</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>The string s encoded first by window.encodeURI(), then inDoubleQuotedAttr(), and finally prefix the resulted string with 'x-' if it begins with 'javascript:' or 'vbscript:' that could possibly lead to script execution</p>
</div>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">string</span>
</dd>
</dl>
<h5>Example</h5>
<pre class="prettyprint"><code>// output context to be applied by this filter.
&lt;a href="http://example.com/{{uriPathInDoubleQuotedAttr(uri_path)}}">link&lt;/a>
&lt;a href="http://example.com/?{{uriQueryInDoubleQuotedAttr(uri_query)}}">link&lt;/a></code></pre>
</dd>
<dt>
<h4 class="name" id="uriPathInHTMLComment"><span class="type-signature"></span>uriPathInHTMLComment<span class="signature">(s)</span><span class="type-signature"> &rarr; {string}</span></h4>
</dt>
<dd>
<div class="description">
<p>This filter is to be placed in HTML Comment state for a URI Path/Query or relative URI.</p>
<ul>
<li><a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/encodeURI">encodeURI | MDN</a></li>
<li><a href="http://tools.ietf.org/html/rfc3986">RFC 3986</a></li>
<li><a href="https://html.spec.whatwg.org/multipage/syntax.html#data-state">HTML5 Data State</a></li>
<li><a href="https://html.spec.whatwg.org/multipage/syntax.html#comment-state">HTML5 Comment State</a></li>
</ul>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>s</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>An untrusted user input, supposedly a URI Path/Query or relative URI</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/yahoo/xss-filters/blob/master/xss-filters.js">xss-filters.js</a>
<span>, </span>
<a href="https://github.com/yahoo/xss-filters/blob/master/xss-filters.js#L410">lineno 410</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>The string s encoded by window.encodeURI(), and finally inHTMLComment()</p>
</div>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">string</span>
</dd>
</dl>
<h5>Example</h5>
<pre class="prettyprint"><code>// output context to be applied by this filter.
&lt;!-- http://example.com/{{uriPathInHTMLComment(uri_path)}} -->
&lt;!-- http://example.com/?{{uriQueryInHTMLComment(uri_query)}} --></code></pre>
</dd>
<dt>
<h4 class="name" id="uriPathInHTMLData"><span class="type-signature"></span>uriPathInHTMLData<span class="signature">(s)</span><span class="type-signature"> &rarr; {string}</span></h4>
</dt>
<dd>
<div class="description">
<p>This filter is to be placed in HTML Data state for a URI Path/Query or relative URI.</p>
<p>Notice: The actual implmentation skips inHTMLData(), since '&lt;' is already encoded as '%3C' by encodeURI().</p>
<ul>
<li><a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/encodeURI">encodeURI | MDN</a></li>
<li><a href="http://tools.ietf.org/html/rfc3986">RFC 3986</a></li>
<li><a href="https://html.spec.whatwg.org/multipage/syntax.html#data-state">HTML5 Data State</a></li>
</ul>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>s</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>An untrusted user input, supposedly a URI Path/Query or relative URI</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/yahoo/xss-filters/blob/master/xss-filters.js">xss-filters.js</a>
<span>, </span>
<a href="https://github.com/yahoo/xss-filters/blob/master/xss-filters.js#L384">lineno 384</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>The string s encoded by window.encodeURI() and then inHTMLData()</p>
</div>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">string</span>
</dd>
</dl>
<h5>Example</h5>
<pre class="prettyprint"><code>// output context to be applied by this filter.
&lt;a href="http://example.com/">http://example.com/{{uriPathInHTMLData(uri_path)}}&lt;/a>
&lt;a href="http://example.com/">http://example.com/?{{uriQueryInHTMLData(uri_query)}}&lt;/a></code></pre>
</dd>
<dt>
<h4 class="name" id="uriPathInSingleQuotedAttr"><span class="type-signature"></span>uriPathInSingleQuotedAttr<span class="signature">(s)</span><span class="type-signature"> &rarr; {string}</span></h4>
</dt>
<dd>
<div class="description">
<p>This filter is to be placed in HTML Attribute Value (single-quoted) state for a URI Path/Query or relative URI.<br>
The correct order of encoders is thus: first window.encodeURI(), then inSingleQuotedAttr(), and finally prefix the resulted string with 'x-' if it begins with 'javascript:' or 'vbscript:' that could possibly lead to script execution</p>
<ul>
<li><a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/encodeURI">encodeURI | MDN</a></li>
<li><a href="http://tools.ietf.org/html/rfc3986">RFC 3986</a></li>
<li><a href="https://html.spec.whatwg.org/multipage/syntax.html#attribute-value-(single-quoted)-state">HTML5 Attribute Value (Single-Quoted) State</a></li>
</ul>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>s</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>An untrusted user input, supposedly a URI Path/Query or relative URI</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/yahoo/xss-filters/blob/master/xss-filters.js">xss-filters.js</a>
<span>, </span>
<a href="https://github.com/yahoo/xss-filters/blob/master/xss-filters.js#L305">lineno 305</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>The string s encoded first by window.encodeURI(), then inSingleQuotedAttr(), and finally prefix the resulted string with 'x-' if it begins with 'javascript:' or 'vbscript:' that could possibly lead to script execution</p>
</div>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">string</span>
</dd>
</dl>
<h5>Example</h5>
<pre class="prettyprint"><code>// output context to be applied by this filter.
&lt;a href='http://example.com/{{uriPathInSingleQuotedAttr(uri_path)}}'>link&lt;/a>
&lt;a href='http://example.com/?{{uriQueryInSingleQuotedAttr(uri_query)}}'>link&lt;/a></code></pre>
</dd>
<dt>
<h4 class="name" id="uriPathInUnQuotedAttr"><span class="type-signature"></span>uriPathInUnQuotedAttr<span class="signature">(s)</span><span class="type-signature"> &rarr; {string}</span></h4>
</dt>
<dd>
<div class="description">
<p>This filter is to be placed in HTML Attribute Value (unquoted) state for a URI Path/Query or relative URI.<br>
The correct order of encoders is thus: first the built-in encodeURI(), then inUnQuotedAttr(), and finally prefix the resulted string with 'x-' if it begins with 'javascript:' or 'vbscript:' that could possibly lead to script execution</p>
<ul>
<li><a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/encodeURI">encodeURI | MDN</a></li>
<li><a href="http://tools.ietf.org/html/rfc3986">RFC 3986</a></li>
<li><a href="https://html.spec.whatwg.org/multipage/syntax.html#attribute-value-(unquoted)-state">HTML5 Attribute Value (Unquoted) State</a></li>
</ul>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>s</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>An untrusted user input, supposedly a URI Path/Query or relative URI</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/yahoo/xss-filters/blob/master/xss-filters.js">xss-filters.js</a>
<span>, </span>
<a href="https://github.com/yahoo/xss-filters/blob/master/xss-filters.js#L358">lineno 358</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>The string s encoded first by window.encodeURI(), then inUnQuotedAttr(), and finally prefix the resulted string with 'x-' if it begins with 'javascript:' or 'vbscript:' that could possibly lead to script execution</p>
</div>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">string</span>
</dd>
</dl>
<h5>Example</h5>
<pre class="prettyprint"><code>// output context to be applied by this filter.
&lt;a href=http://example.com/{{uriPathInUnQuotedAttr(uri_path)}}>link&lt;/a>
&lt;a href=http://example.com/?{{uriQueryInUnQuotedAttr(uri_query)}}>link&lt;/a></code></pre>
</dd>
<dt>
<h4 class="name" id="uriQueryInDoubleQuotedAttr"><span class="type-signature"></span>uriQueryInDoubleQuotedAttr<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>This is an alias of <a href="module-xss-filters.html#uriPathInDoubleQuotedAttr">module:xss-filters#uriPathInDoubleQuotedAttr</a></p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/yahoo/xss-filters/blob/master/xss-filters.js">xss-filters.js</a>
<span>, </span>
<a href="https://github.com/yahoo/xss-filters/blob/master/xss-filters.js#L444">lineno 444</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="uriQueryInHTMLComment"><span class="type-signature"></span>uriQueryInHTMLComment<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>This is an alias of <a href="module-xss-filters.html#uriPathInHTMLComment">module:xss-filters#uriPathInHTMLComment</a></p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/yahoo/xss-filters/blob/master/xss-filters.js">xss-filters.js</a>
<span>, </span>
<a href="https://github.com/yahoo/xss-filters/blob/master/xss-filters.js#L468">lineno 468</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="uriQueryInHTMLData"><span class="type-signature"></span>uriQueryInHTMLData<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>This is an alias of <a href="module-xss-filters.html#uriPathInHTMLData">module:xss-filters#uriPathInHTMLData</a></p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/yahoo/xss-filters/blob/master/xss-filters.js">xss-filters.js</a>
<span>, </span>
<a href="https://github.com/yahoo/xss-filters/blob/master/xss-filters.js#L460">lineno 460</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="uriQueryInSingleQuotedAttr"><span class="type-signature"></span>uriQueryInSingleQuotedAttr<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>This is an alias of <a href="module-xss-filters.html#uriPathInSingleQuotedAttr">module:xss-filters#uriPathInSingleQuotedAttr</a></p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/yahoo/xss-filters/blob/master/xss-filters.js">xss-filters.js</a>
<span>, </span>
<a href="https://github.com/yahoo/xss-filters/blob/master/xss-filters.js#L436">lineno 436</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="uriQueryInUnQuotedAttr"><span class="type-signature"></span>uriQueryInUnQuotedAttr<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>This is an alias of <a href="module-xss-filters.html#uriPathInUnQuotedAttr">module:xss-filters#uriPathInUnQuotedAttr</a></p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/yahoo/xss-filters/blob/master/xss-filters.js">xss-filters.js</a>
<span>, </span>
<a href="https://github.com/yahoo/xss-filters/blob/master/xss-filters.js#L452">lineno 452</a>
</li>
</ul></dd>
</dl>
</dd>
</dl>
</article>
</section>
</div>
<br>
<h6><em>Generated with <a href="https://github.com/thlorenz/wicked">wicked</a>.</em></h6>
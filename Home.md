xss-filters API
=========
For all the examples below, we use {{{ }}} to indicate output expression to ease illustrations

<dl>

<dt>
<h3 class="name" name="inHTMLComment"><span class="type-signature">inHTMLComment</span>(s) &rarr; {string}</h3>
</dt>
<dd>
<div class="description">
<p>This filter is to be placed in HTML Comment context</p>
<ul>
<li><a href="http://shazzer.co.uk/vector/Characters-that-close-a-HTML-comment-3">Shazzer - Closing comments for -.-></a>
<li><a href="http://shazzer.co.uk/vector/Characters-that-close-a-HTML-comment">Shazzer - Closing comments for --.></a>
<li><a href="http://shazzer.co.uk/vector/Characters-that-close-a-HTML-comment-0021">Shazzer - Closing comments for .></a>
<li><a href="https://html.spec.whatwg.org/multipage/syntax.html#comment-start-state">HTML5 Comment Start State</a></li>
<li><a href="https://html.spec.whatwg.org/multipage/syntax.html#comment-start-dash-state">HTML5 Comment Start Dash State</a></li>
<li><a href="https://html.spec.whatwg.org/multipage/syntax.html#comment-state">HTML5 Comment State</a></li>
<li><a href="https://html.spec.whatwg.org/multipage/syntax.html#comment-end-dash-state">HTML5 Comment End Dash State</a></li>
<li><a href="https://html.spec.whatwg.org/multipage/syntax.html#comment-end-state">HTML5 Comment End State</a></li>
<li><a href="https://html.spec.whatwg.org/multipage/syntax.html#comment-end-bang-state">HTML5 Comment End Bang State</a></li>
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

<h5>Returns:</h5>
<div class="param-desc">
<p>All NULL characters in s are first replaced with \uFFFD. If s contains -->, --!>, or starts with -*>, insert a space right before > to stop state breaking at &lt;!--{{{yc s}}}. If s ends with --!, --, or -, append a space to stop collaborative state breaking at {{{yc s}}}>, {{{yc s}}}!>, {{{yc s}}}-!>, {{{yc s}}}->. If s contains ]> or ends with ], append a space after ] is verified in IE to stop IE conditional comments.</p>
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
&lt;!-- {{{inHTMLComment html_comment}}} --></code></pre>
</dd>

<dt>
<h3 class="name" id="inHTMLData"><span class="type-signature">inHTMLData</span>(s) &rarr; {string}</h3>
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
&lt;div>{{{inHTMLData htmlData}}}&lt;/div></code></pre>
</dd>

<dt>
<h3 class="name" id="inDoubleQuotedAttr"><span class="type-signature">inDoubleQuotedAttr</span>(s) &rarr; {string}</h3>
</dt>
<dd>
<div class="description">
<p></p><p class="warning">Warning: This is NOT designed for any onX (e.g., onclick) attributes!</p><p></p>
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
&lt;input name="firstname" value="{{{inDoubleQuotedAttr firstname}}}" /></code></pre>
</dd>

<dt>
<h3 class="name" id="inSingleQuotedAttr"><span class="type-signature">inSingleQuotedAttr</span>(s) &rarr; {string}</h3>
</dt>
<dd>
<div class="description">
<p></p><p class="warning">Warning: This is NOT designed for any onX (e.g., onclick) attributes!</p><p></p>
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

<h5>Returns:</h5>
<div class="param-desc">
<p>The string s with any single-quote characters encoded into '&amp;'.</p>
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
&lt;input name='firstname' value='{{{inSingleQuotedAttr firstname}}}' /></code></pre>
</dd>
<dt>
<h3 class="name" id="inUnQuotedAttr"><span class="type-signature">inUnQuotedAttr</span>(s) &rarr; {string}</h3>
</dt>
<dd>
<div class="description">
<p class="warning">Warning: This is NOT designed for any onX (e.g., onclick) attributes!</p><p></p>
<p class="warning">Warning: If you're working on URI/components, use the more specific uri___InUnQuotedAttr filter </p>
<p>Regarding \uFFFD injection, given &lt;input id={{{id}}} name="passwd">,<br/>
       Rationale 1: our belief is that developers wouldn't expect when id equals an
         empty string would result in ' name="passwd"' rendered as 
         attribute value, even though this is how HTML5 is specified.<br/>
       Rationale 2: an empty or all null string (for IE) can 
         effectively alter its immediate subsequent state, we choose
         \uFFFD to end the unquoted attr 
         state, which therefore will not mess up later contexts.<br/>
       Rationale 3: Since IE 6, it is verified that NULL chars are stripped.<br/>
       Reference: https://html.spec.whatwg.org/multipage/syntax.html#attribute-value-(unquoted)-state</p>
<ul>
<li><a href="https://html.spec.whatwg.org/multipage/syntax.html#attribute-value-(unquoted)-state">HTML5 Attribute Value (Unquoted) State</a></li>
<li><a href="https://html.spec.whatwg.org/multipage/syntax.html#before-attribute-value-state">HTML5 Before Attribute Value State</a></li>
<li><a href="http://shazzer.co.uk/database/All/Characters-which-break-attributes-without-quotes">Shazzer - Characters-which-break-attributes-without-quotes</a></li>
<li><a href="http://shazzer.co.uk/vector/Characters-allowed-attribute-quote">Shazzer - Characters-allowed-attribute-quote</a></li>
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

<h5>Returns:</h5>
<div class="param-desc">
<p>The string s with any tab, LF, FF, space, and '>' encoded. If the first char is either ' " or `, it is also encoded. If an empty string is encountered, return a NULL character '\u0000'.</p>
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
&lt;input name="firstname" value={{{inUnQuotedAttr firstname}}} /></code></pre>
</dd>


<dt>
<h3 class="name" id="uriInHTMLComment"><span class="type-signature">uriInHTMLComment</span>(s) &rarr; {string}</h3>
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
&lt;!-- {{{uriInHTMLComment full_uri}}} --></code></pre>
</dd>
<dt>
<h3 class="name" id="uriInHTMLData"><span class="type-signature">uriInHTMLData</span>(s) &rarr; {string}</h3>
</dt>
<dd>
<div class="description">
<p>This filter is to be placed in HTML Data state for an <strong>absolute</strong> URI.</p>
<p>Notice: The actual implementation skips inHTMLData(), since '&lt;' is already encoded as '%3C' by encodeURI().</p>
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
&lt;a href="/somewhere">{{{uriInHTMLData full_uri}}}&lt;/a></code></pre>
</dd>
<dt>
<h3 class="name" id="uriInDoubleQuotedAttr"><span class="type-signature">uriInDoubleQuotedAttr</span>(s) &rarr; {string}</h3>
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
&lt;a href="{{{uriInDoubleQuotedAttr full_uri}}}">link&lt;/a></code></pre>
</dd>
<dt>
<h3 class="name" id="uriInSingleQuotedAttr"><span class="type-signature">uriInSingleQuotedAttr</span>(s) &rarr; {string}</h3>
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
&lt;a href='{{{uriInSingleQuotedAttr full_uri}}}'>link&lt;/a></code></pre>
</dd>
<dt>
<h3 class="name" id="uriInUnQuotedAttr"><span class="type-signature">uriInUnQuotedAttr</span>(s) &rarr; {string}</h3>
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
&lt;a href={{{uriInUnQuotedAttr full_uri}}}>link&lt;/a></code></pre>
</dd>



<dt>
<h3 class="name" id="uriPathInHTMLComment"><span class="type-signature">uriPathInHTMLComment</span>(s) &rarr; {string}</h3>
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
&lt;!-- http://example.com/{{{uriPathInHTMLComment uri_path}}} -->
&lt;!-- http://example.com/?{{{uriQueryInHTMLComment uri_query}}} --></code></pre>
</dd>
<dt>
<h3 class="name" id="uriPathInHTMLData"><span class="type-signature">uriPathInHTMLData</span>(s) &rarr; {string}</h3>
</dt>
<dd>
<div class="description">
<p>This filter is to be placed in HTML Data state for a URI Path/Query or relative URI.</p>
<p>Notice: The actual implementation skips inHTMLData(), since '&lt;' is already encoded as '%3C' by encodeURI().</p>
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
&lt;a href="http://example.com/">http://example.com/{{{uriPathInHTMLData uri_path}}}&lt;/a>
&lt;a href="http://example.com/">http://example.com/?{{{uriQueryInHTMLData uri_query}}}&lt;/a></code></pre>
</dd>

<dt>
<h3 class="name" id="uriPathInDoubleQuotedAttr"><span class="type-signature">uriPathInDoubleQuotedAttr</span>(s) &rarr; {string}</h3>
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
&lt;a href="http://example.com/{{{uriPathInDoubleQuotedAttr uri_path}}}">link&lt;/a>
&lt;a href="http://example.com/?{{{uriQueryInDoubleQuotedAttr uri_query}}}">link&lt;/a></code></pre>
</dd>

<dt>
<h3 class="name" id="uriPathInSingleQuotedAttr"><span class="type-signature">uriPathInSingleQuotedAttr</span>(s) &rarr; {string}</h3>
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
&lt;a href='http://example.com/{{{uriPathInSingleQuotedAttr uri_path}}}'>link&lt;/a>
&lt;a href='http://example.com/?{{{uriQueryInSingleQuotedAttr uri_query}}}'>link&lt;/a></code></pre>
</dd>
<dt>
<h3 class="name" id="uriPathInUnQuotedAttr"><span class="type-signature">uriPathInUnQuotedAttr</span>(s) &rarr; {string}</h3>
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
&lt;a href=http://example.com/{{{uriPathInUnQuotedAttr uri_path}}}>link&lt;/a>
&lt;a href=http://example.com/?{{{uriQueryInUnQuotedAttr uri_query}}}>link&lt;/a></code></pre>
</dd>

<dt>
<h3 class="name" id="uriQueryInHTMLComment"><span class="type-signature">uriQueryInHTMLComment</span>(s) &rarr; {string}</h3>
</dt>
<dd>
<div class="description">
<p>This is an alias of <a href="#uricomponentinhtmlcomments--string">uriPathInHTMLComment</a></p>
</div>

</dd>
<dt>
<h3 class="name" id="uriQueryInHTMLData"><span class="type-signature">uriQueryInHTMLData</span>(s) &rarr; {string}</h3>
</dt>
<dd>
<div class="description">
<p>This is an alias of <a href="#uricomponentinhtmldatas--string">uriPathInHTMLData</a></p>
</div>

</dd>

<dt>
<h3 class="name" id="uriQueryInDoubleQuotedAttr"><span class="type-signature">uriQueryInDoubleQuotedAttr</span>(s) &rarr; {string}</h3>
</dt>
<dd>
<div class="description">
<p>This is an alias of <a href="#uripathindoublequotedattrs--string">uriPathInDoubleQuotedAttr</a></p>
</div>

</dd>
<dt>
<h3 class="name" id="uriQueryInSingleQuotedAttr"><span class="type-signature">uriQueryInSingleQuotedAttr</span>(s) &rarr; {string}</h3>
</dt>
<dd>
<div class="description">
<p>This is an alias of <a href="#uripathinsinglequotedattrs--string">uriPathInSingleQuotedAttr</a></p>
</div>

</dd>
<dt>
<h3 class="name" id="uriQueryInUnQuotedAttr"><span class="type-signature">uriQueryInUnQuotedAttr</span>(s) &rarr; {string}</h3>
</dt>
<dd>
<div class="description">
<p>This is an alias of <a href="#uripathinunquotedattrs--string">uriPathInUnQuotedAttr</a></p>
</div>

</dd>


<dt>
<h3 class="name" id="uriComponentInHTMLComment"><span class="type-signature">uriComponentInHTMLComment</span>(s) &rarr; {string}</h3>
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
&lt;!-- http://example.com/?q={{{uriComponentInHTMLComment uri_component}}} -->
&lt;!-- http://example.com/#{{{uriComponentInHTMLComment uri_fragment}}} --></code></pre>
</dd>
<dt>
<h3 class="name" id="uriComponentInHTMLData"><span class="type-signature">uriComponentInHTMLData</span>(s) &rarr; {string}</h3>
</dt>
<dd>
<div class="description">
<p>This filter is to be placed in HTML Data state for a URI Component.</p>
<p>Notice: The actual implementation skips inHTMLData(), since '&lt;' is already encoded as '%3C' by encodeURIComponent().</p>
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
&lt;a href="http://example.com/">http://example.com/?q={{{uriComponentInHTMLData uri_component}}}&lt;/a>
&lt;a href="http://example.com/">http://example.com/#{{{uriComponentInHTMLData uri_fragment}}}&lt;/a></code></pre>
</dd>

<dt>
<h3 class="name" id="uriComponentInDoubleQuotedAttr"><span class="type-signature">uriComponentInDoubleQuotedAttr</span>(s) &rarr; {string}</h3>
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
&lt;a href="http://example.com/?q={{{uriComponentInDoubleQuotedAttr uri_component}}}">link&lt;/a></code></pre>
</dd>
<dt>
<h3 class="name" id="uriComponentInSingleQuotedAttr"><span class="type-signature">uriComponentInSingleQuotedAttr</span>(s) &rarr; {string}</h3>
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
&lt;a href='http://example.com/?q={{{uriComponentInSingleQuotedAttr uri_component}}}'>link&lt;/a></code></pre>
</dd>
<dt>
<h3 class="name" id="uriComponentInUnQuotedAttr"><span class="type-signature">uriComponentInUnQuotedAttr</span>(s) &rarr; {string}</h3>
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
&lt;a href=http://example.com/?q={{{uriComponentInUnQuotedAttr uri_component}}}>link&lt;/a></code></pre>
</dd>

<dt>
<h3 class="name" id="uriFragmentInHTMLComment"><span class="type-signature">uriFragmentInHTMLComment</span>(s) &rarr; {string}</h3>
</dt>
<dd>
<div class="description">
<p>This is an alias of <a href="#uricomponentinhtmlcomments--string">uriComponentInHTMLComment</a></p>
</div>

</dd>
<dt>
<h3 class="name" id="uriFragmentInHTMLData"><span class="type-signature">uriFragmentInHTMLData</span>(s) &rarr; {string}</h3>
</dt>
<dd>
<div class="description">
<p>This is an alias of <a href="#uricomponentinhtmldatas--string">uriComponentInHTMLData</a></p>
</div>

</dd>

<dt>
<h3 class="name" id="uriFragmentInDoubleQuotedAttr"><span class="type-signature">uriFragmentInDoubleQuotedAttr</span>(s) &rarr; {string}</h3>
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
&lt;a href="http://example.com/#{{{uriFragmentInDoubleQuotedAttr uri_fragment}}}">link&lt;/a></code></pre>
</dd>

<dt>
<h3 class="name" id="uriFragmentInSingleQuotedAttr"><span class="type-signature">uriFragmentInSingleQuotedAttr</span>(s) &rarr; {string}</h3>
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
&lt;a href='http://example.com/#{{{uriFragmentInSingleQuotedAttr uri_fragment}}}'>link&lt;/a></code></pre>
</dd>
<dt>
<h3 class="name" id="uriFragmentInUnQuotedAttr"><span class="type-signature">uriFragmentInUnQuotedAttr</span>(s) &rarr; {string}</h3>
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
&lt;a href=http://example.com/#{{{uriFragmentInUnQuotedAttr uri_fragment}}}>link&lt;/a></code></pre>
</dd>


</dl>
</article>
</section>
</div>
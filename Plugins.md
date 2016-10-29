## Classes

<dl>
<dt><a href="#DataLoader">DataLoader</a></dt>
<dd></dd>
<dt><a href="#Kaas/plugins/EditMenu">Kaas/plugins/EditMenu</a></dt>
<dd></dd>
<dt><a href="#HiddenColumns">HiddenColumns</a></dt>
<dd><p>Created by mbroersen on 10/2/16.</p>
</dd>
<dt><a href="#MultiEdit">MultiEdit</a></dt>
<dd></dd>
<dt><a href="#ScrollToTop">ScrollToTop</a></dt>
<dd></dd>
</dl>

<a name="DataLoader"></a>

## DataLoader
**Kind**: global class  

* [DataLoader](#DataLoader)
    * [new DataLoader([options])](#new_DataLoader_new)
    * [.currentRequest](#DataLoader+currentRequest) : <code>Request</code>
    * [.options](#DataLoader+options) : <code>Object</code>
    * [.searchButton](#DataLoader+searchButton) : <code>HTMLElement</code>
    * [.url](#DataLoader+url) : <code>String</code>
    * [.form](#DataLoader+form) : <code>HTMLFormElement</code>
    * [.limit](#DataLoader+limit) : <code>number</code>
    * [.data](#DataLoader+data) : <code>Object</code>
    * [.offset](#DataLoader+offset) : <code>number</code>
    * [.onLoadStart](#DataLoader+onLoadStart) : <code>function</code>

<a name="new_DataLoader_new"></a>

### new DataLoader([options])

| Param | Type |
| --- | --- |
| [options] | <code>Object</code> | 
| [options.button] | <code>HTMLElement</code> | 
| [options.url] | <code>String</code> | 
| [options.form] | <code>HTMLFormElement</code> | 
| [options.limit] | <code>number</code> | 
| [options.data] | <code>Object</code> | 
| [options.onLoadStart] | <code>function</code> | 

**Example**  
```js
var options = {
 button: document.querySelector('#btn-reload'),
 url: '/test.php',
 form: document.querySelector('form'),
 limit: 200,
 data: {test: test}, //adds parameter test to form post-data
 onLoadStart: function () {
     alert('start loading');
 }
}

new Kaas.plugins.DataLoader(options);
```
<a name="DataLoader+currentRequest"></a>

### dataLoader.currentRequest : <code>Request</code>
**Kind**: instance property of <code>[DataLoader](#DataLoader)</code>  
<a name="DataLoader+options"></a>

### dataLoader.options : <code>Object</code>
**Kind**: instance property of <code>[DataLoader](#DataLoader)</code>  
<a name="DataLoader+searchButton"></a>

### dataLoader.searchButton : <code>HTMLElement</code>
**Kind**: instance property of <code>[DataLoader](#DataLoader)</code>  
**Default**: <code>document.querySelector(&#x27;#btn-reload&#x27;)</code>  
<a name="DataLoader+url"></a>

### dataLoader.url : <code>String</code>
**Kind**: instance property of <code>[DataLoader](#DataLoader)</code>  
<a name="DataLoader+form"></a>

### dataLoader.form : <code>HTMLFormElement</code>
**Kind**: instance property of <code>[DataLoader](#DataLoader)</code>  
**Default**: <code>document.querySelector(&#x27;form&#x27;);</code>  
<a name="DataLoader+limit"></a>

### dataLoader.limit : <code>number</code>
**Kind**: instance property of <code>[DataLoader](#DataLoader)</code>  
**Default**: <code>200</code>  
<a name="DataLoader+data"></a>

### dataLoader.data : <code>Object</code>
**Kind**: instance property of <code>[DataLoader](#DataLoader)</code>  
**Default**: <code>{Object} empty object</code>  
<a name="DataLoader+offset"></a>

### dataLoader.offset : <code>number</code>
**Kind**: instance property of <code>[DataLoader](#DataLoader)</code>  
**Default**: <code>0</code>  
<a name="DataLoader+onLoadStart"></a>

### dataLoader.onLoadStart : <code>function</code>
**Kind**: instance property of <code>[DataLoader](#DataLoader)</code>  
**Default**: <code>{Function} empty function</code>  
<a name="Kaas/plugins/EditMenu"></a>

## Kaas/plugins/EditMenu
**Kind**: global class  
<a name="new_Kaas/plugins/EditMenu_new"></a>

### new EditMenu([options], HTMLElement)

| Param | Description |
| --- | --- |
| [options] |  |
| HTMLElement | [options.element] |

**Example**  
```js
var options = {
 element: document.querySelector('#datagrid-edit-menu')
};

new Kaas.plugin.EditMenu(options);
```
<a name="HiddenColumns"></a>

## HiddenColumns
Created by mbroersen on 10/2/16.

**Kind**: global class  

* [HiddenColumns](#HiddenColumns)
    * [new HiddenColumns([options])](#new_HiddenColumns_new)
    * [.presets](#HiddenColumns+presets) : <code>HTMLElement</code>
    * [.checkboxContainer](#HiddenColumns+checkboxContainer) : <code>HTMLElement</code>
    * [.checkboxes](#HiddenColumns+checkboxes) : <code>NodeList</code>
    * [.init(e)](#HiddenColumns+init)
    * [.hide()](#HiddenColumns+hide)
    * [.handlePresets()](#HiddenColumns+handlePresets)

<a name="new_HiddenColumns_new"></a>

### new HiddenColumns([options])

| Param | Type |
| --- | --- |
| [options] |  | 
| [options.presets] | <code>HTMLElement</code> | 
| [options.checkboxContainer] | <code>HTMLElement</code> | 

**Example**  
```js
var options = {
     presets: document.querySelectorAll('.datagrid-column-preset-toggle'),
     checkboxContainer: document.querySelectorAll('#checkbox-filters'),
 }

 new Kaas.plugins.HiddenColumns(options);
```
<a name="HiddenColumns+presets"></a>

### hiddenColumns.presets : <code>HTMLElement</code>
**Kind**: instance property of <code>[HiddenColumns](#HiddenColumns)</code>  
**Default**: <code>document.querySelectorAll(&quot;.datagrid-column-preset-toggle&quot;)</code>  
<a name="HiddenColumns+checkboxContainer"></a>

### hiddenColumns.checkboxContainer : <code>HTMLElement</code>
**Kind**: instance property of <code>[HiddenColumns](#HiddenColumns)</code>  
**Default**: <code>document.querySelector(&quot;#checkbox-filters&quot;)</code>  
<a name="HiddenColumns+checkboxes"></a>

### hiddenColumns.checkboxes : <code>NodeList</code>
**Kind**: instance property of <code>[HiddenColumns](#HiddenColumns)</code>  
<a name="HiddenColumns+init"></a>

### hiddenColumns.init(e)
**Kind**: instance method of <code>[HiddenColumns](#HiddenColumns)</code>  

| Param |
| --- |
| e | 

<a name="HiddenColumns+hide"></a>

### hiddenColumns.hide()
**Kind**: instance method of <code>[HiddenColumns](#HiddenColumns)</code>  
<a name="HiddenColumns+handlePresets"></a>

### hiddenColumns.handlePresets()
**Kind**: instance method of <code>[HiddenColumns](#HiddenColumns)</code>  
<a name="MultiEdit"></a>

## MultiEdit
**Kind**: global class  
<a name="new_MultiEdit_new"></a>

### new MultiEdit([options])

| Param | Type |
| --- | --- |
| [options] |  | 
| [options.url] | <code>String</code> | 
| [options.onStart] | <code>function</code> | 
| [options.onSuccess] | <code>function</code> | 
| [options.onFail] | <code>function</code> | 
| [options.onNoChanges] | <code>function</code> | 

**Example**  
```js
var options = {
 url: '/save.php'
 onStart: function () { alert('start')},
 onSuccess: function () { alert('edit successfull')},
 onFail: function () { alert('error')},
 onNoChanges: function ( alert('nothing changed') )
};

new Kaas.plugins.MultiEdit(options);
```
<a name="ScrollToTop"></a>

## ScrollToTop
**Kind**: global class  

* [ScrollToTop](#ScrollToTop)
    * [new ScrollToTop(options)](#new_ScrollToTop_new)
    * [.getTotalTop(ele)](#ScrollToTop+getTotalTop) ⇒ <code>number</code>
    * [.onMouseLeave()](#ScrollToTop+onMouseLeave)
    * [.onFocus()](#ScrollToTop+onFocus)

<a name="new_ScrollToTop_new"></a>

### new ScrollToTop(options)

| Param |
| --- |
| options | 

<a name="ScrollToTop+getTotalTop"></a>

### scrollToTop.getTotalTop(ele) ⇒ <code>number</code>
**Kind**: instance method of <code>[ScrollToTop](#ScrollToTop)</code>  

| Param |
| --- |
| ele | 

<a name="ScrollToTop+onMouseLeave"></a>

### scrollToTop.onMouseLeave()
**Kind**: instance method of <code>[ScrollToTop](#ScrollToTop)</code>  
<a name="ScrollToTop+onFocus"></a>

### scrollToTop.onFocus()
**Kind**: instance method of <code>[ScrollToTop](#ScrollToTop)</code>  

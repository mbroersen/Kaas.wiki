<a name="kaas/Datagrid"></a>

## kaas/Datagrid
**Kind**: global class  

* [kaas/Datagrid](#kaas/Datagrid)
    * [new DataGrid([options])](#new_kaas/Datagrid_new)
    * [.element](#kaas/Datagrid+element) : <code>HTMLTableElement</code> &#124; <code>boolean</code>
    * [.reset()](#kaas/Datagrid+reset)
    * [.hideColumns(columns)](#kaas/Datagrid+hideColumns)
    * [.updateCellData(cell, data)](#kaas/Datagrid+updateCellData)
    * [.getFormsData()](#kaas/Datagrid+getFormsData) ⇒ <code>Object</code>
    * [.onSave()](#kaas/Datagrid+onSave)
    * [.onCancel()](#kaas/Datagrid+onCancel)
    * [.enableHeaderSort()](#kaas/Datagrid+enableHeaderSort)
    * [.addRows(json)](#kaas/Datagrid+addRows)
    * [.setStatusText()](#kaas/Datagrid+setStatusText)
    * [.renderText(text)](#kaas/Datagrid+renderText)
    * [.render()](#kaas/Datagrid+render)
    * [.selectAll(checked)](#kaas/Datagrid+selectAll)
    * [.setSortDirection(dir)](#kaas/Datagrid+setSortDirection)
    * [.sort(field, dir)](#kaas/Datagrid+sort)
    * [.setSortHeader(field)](#kaas/Datagrid+setSortHeader)
    * [.createInitEvent()](#kaas/Datagrid+createInitEvent) ⇒ <code>CustomEvent</code>
    * [.createPreSaveEvent()](#kaas/Datagrid+createPreSaveEvent) ⇒ <code>CustomEvent</code>
    * [.createScrollFocusEvent()](#kaas/Datagrid+createScrollFocusEvent) ⇒ <code>CustomEvent</code>
    * [.createOnSaveEvent()](#kaas/Datagrid+createOnSaveEvent) ⇒ <code>CustomEvent</code>
    * [.createAfterScrollEvent()](#kaas/Datagrid+createAfterScrollEvent) ⇒ <code>CustomEvent</code>
    * [.createResetEvent()](#kaas/Datagrid+createResetEvent) ⇒ <code>CustomEvent</code>
    * [.getSortSettings()](#kaas/Datagrid+getSortSettings) ⇒ <code>Object</code>
    * [.registerPlugin(plugin)](#kaas/Datagrid+registerPlugin)

<a name="new_kaas/Datagrid_new"></a>

### new DataGrid([options])

| Param | Type |
| --- | --- |
| [options] | <code>Object</code> | 
| [options.element] | <code>HTMLElement</code> | 
| [options.rowFormatter] | <code>function</code> | 
| [options.cellFormatters] | <code>Object</code> | 
| [options.summaryFields] | <code>Object</code> | 
| [options.selectable] | <code>boolean</code> | 
| [options.statusText] | <code>String</code> | 
| [options.plugins] | <code>Array</code> | 

<a name="kaas/Datagrid+element"></a>

### kaas/Datagrid.element : <code>HTMLTableElement</code> &#124; <code>boolean</code>
**Kind**: instance property of <code>[kaas/Datagrid](#kaas/Datagrid)</code>  
<a name="kaas/Datagrid+reset"></a>

### kaas/Datagrid.reset()
**Kind**: instance method of <code>[kaas/Datagrid](#kaas/Datagrid)</code>  
<a name="kaas/Datagrid+hideColumns"></a>

### kaas/Datagrid.hideColumns(columns)
**Kind**: instance method of <code>[kaas/Datagrid](#kaas/Datagrid)</code>  

| Param |
| --- |
| columns | 

<a name="kaas/Datagrid+updateCellData"></a>

### kaas/Datagrid.updateCellData(cell, data)
**Kind**: instance method of <code>[kaas/Datagrid](#kaas/Datagrid)</code>  

| Param |
| --- |
| cell | 
| data | 

<a name="kaas/Datagrid+getFormsData"></a>

### kaas/Datagrid.getFormsData() ⇒ <code>Object</code>
**Kind**: instance method of <code>[kaas/Datagrid](#kaas/Datagrid)</code>  
<a name="kaas/Datagrid+onSave"></a>

### kaas/Datagrid.onSave()
**Kind**: instance method of <code>[kaas/Datagrid](#kaas/Datagrid)</code>  
<a name="kaas/Datagrid+onCancel"></a>

### kaas/Datagrid.onCancel()
**Kind**: instance method of <code>[kaas/Datagrid](#kaas/Datagrid)</code>  
<a name="kaas/Datagrid+enableHeaderSort"></a>

### kaas/Datagrid.enableHeaderSort()
**Kind**: instance method of <code>[kaas/Datagrid](#kaas/Datagrid)</code>  
<a name="kaas/Datagrid+addRows"></a>

### kaas/Datagrid.addRows(json)
**Kind**: instance method of <code>[kaas/Datagrid](#kaas/Datagrid)</code>  

| Param |
| --- |
| json | 

<a name="kaas/Datagrid+setStatusText"></a>

### kaas/Datagrid.setStatusText()
**Kind**: instance method of <code>[kaas/Datagrid](#kaas/Datagrid)</code>  
<a name="kaas/Datagrid+renderText"></a>

### kaas/Datagrid.renderText(text)
**Kind**: instance method of <code>[kaas/Datagrid](#kaas/Datagrid)</code>  

| Param |
| --- |
| text | 

<a name="kaas/Datagrid+render"></a>

### kaas/Datagrid.render()
**Kind**: instance method of <code>[kaas/Datagrid](#kaas/Datagrid)</code>  
<a name="kaas/Datagrid+selectAll"></a>

### kaas/Datagrid.selectAll(checked)
**Kind**: instance method of <code>[kaas/Datagrid](#kaas/Datagrid)</code>  

| Param |
| --- |
| checked | 

<a name="kaas/Datagrid+setSortDirection"></a>

### kaas/Datagrid.setSortDirection(dir)
**Kind**: instance method of <code>[kaas/Datagrid](#kaas/Datagrid)</code>  

| Param |
| --- |
| dir | 

<a name="kaas/Datagrid+sort"></a>

### kaas/Datagrid.sort(field, dir)
**Kind**: instance method of <code>[kaas/Datagrid](#kaas/Datagrid)</code>  

| Param |
| --- |
| field | 
| dir | 

<a name="kaas/Datagrid+setSortHeader"></a>

### kaas/Datagrid.setSortHeader(field)
**Kind**: instance method of <code>[kaas/Datagrid](#kaas/Datagrid)</code>  

| Param |
| --- |
| field | 

<a name="kaas/Datagrid+createInitEvent"></a>

### kaas/Datagrid.createInitEvent() ⇒ <code>CustomEvent</code>
**Kind**: instance method of <code>[kaas/Datagrid](#kaas/Datagrid)</code>  
<a name="kaas/Datagrid+createPreSaveEvent"></a>

### kaas/Datagrid.createPreSaveEvent() ⇒ <code>CustomEvent</code>
**Kind**: instance method of <code>[kaas/Datagrid](#kaas/Datagrid)</code>  
<a name="kaas/Datagrid+createScrollFocusEvent"></a>

### kaas/Datagrid.createScrollFocusEvent() ⇒ <code>CustomEvent</code>
**Kind**: instance method of <code>[kaas/Datagrid](#kaas/Datagrid)</code>  
<a name="kaas/Datagrid+createOnSaveEvent"></a>

### kaas/Datagrid.createOnSaveEvent() ⇒ <code>CustomEvent</code>
**Kind**: instance method of <code>[kaas/Datagrid](#kaas/Datagrid)</code>  
<a name="kaas/Datagrid+createAfterScrollEvent"></a>

### kaas/Datagrid.createAfterScrollEvent() ⇒ <code>CustomEvent</code>
**Kind**: instance method of <code>[kaas/Datagrid](#kaas/Datagrid)</code>  
<a name="kaas/Datagrid+createResetEvent"></a>

### kaas/Datagrid.createResetEvent() ⇒ <code>CustomEvent</code>
**Kind**: instance method of <code>[kaas/Datagrid](#kaas/Datagrid)</code>  
<a name="kaas/Datagrid+getSortSettings"></a>

### kaas/Datagrid.getSortSettings() ⇒ <code>Object</code>
**Kind**: instance method of <code>[kaas/Datagrid](#kaas/Datagrid)</code>  
<a name="kaas/Datagrid+registerPlugin"></a>

### kaas/Datagrid.registerPlugin(plugin)
**Kind**: instance method of <code>[kaas/Datagrid](#kaas/Datagrid)</code>  

| Param |
| --- |
| plugin | 


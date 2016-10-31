<script src="https://gist.github.com/mbroersen/d4eee09d73c9885b0b6e330558f75297.js"></script>


<a name="Kaas/Datagrid"></a>

## Kaas/Datagrid
**Kind**: global class  

* [Kaas/Datagrid](#Kaas/Datagrid)
    * [new DataGrid([options])](#new_Kaas/Datagrid_new)
    * [.sortHandler](#Kaas/Datagrid+sortHandler) : <code>CoreSort</code>
    * [.element](#Kaas/Datagrid+element) : <code>HTMLTableElement</code> &#124; <code>boolean</code>
    * [.yScrollContainer](#Kaas/Datagrid+yScrollContainer) : <code>Node</code>
    * [.summaryRegister](#Kaas/Datagrid+summaryRegister) : <code>DataSummary</code>
    * [.summaryFields](#Kaas/Datagrid+summaryFields) : <code>Object</code>
    * [.reset()](#Kaas/Datagrid+reset)
    * [.hideColumns(columns)](#Kaas/Datagrid+hideColumns)
    * [.updateCellData(cell, data)](#Kaas/Datagrid+updateCellData)
    * [.getFormsData()](#Kaas/Datagrid+getFormsData) ⇒ <code>Object</code>
    * [.enableHeaderSort()](#Kaas/Datagrid+enableHeaderSort)
    * [.addRows(json)](#Kaas/Datagrid+addRows)
    * [.renderText(text)](#Kaas/Datagrid+renderText)
    * [.render(force)](#Kaas/Datagrid+render)
    * [.selectAll(checked)](#Kaas/Datagrid+selectAll)
    * [.sort(field, dir)](#Kaas/Datagrid+sort)
    * [.getSortSettings()](#Kaas/Datagrid+getSortSettings) ⇒ <code>Object</code>
    * [.registerPlugin(plugin)](#Kaas/Datagrid+registerPlugin)

<a name="new_Kaas/Datagrid_new"></a>

### new DataGrid([options])

| Param | Type |
| --- | --- |
| [options] | <code>Object</code> | 
| [options.element] | <code>HTMLElement</code> | 
| [options.rowFormatter] | <code>function</code> | 
| [options.summaryFields] | <code>Object</code> | 
| [options.selectable] | <code>boolean</code> | 
| [options.statusText] | <code>String</code> | 
| [options.plugins] | <code>Array</code> | 
| [options.editableCells] | <code>Object</code> | 
| [options.cellFormatters] | <code>Object</code> | 
| [options.sortFormatters] | <code>Object</code> | 
| [options.cellClassFormatters] | <code>Object</code> | 
| [options.rowHandler] | <code>function</code> | 

**Example**  
```js
var getPlugins = function () {
     return [
         new Kaas.plugins.DataLoader({url: './data/cars.json'})
     ]
 };

 var getCellFormatters = function () {
     return {
         model_weight_kg: Kaas.formatters.AmountFormat.format
     }
  };

 var getSummaryFields = function () {
     return {
         model_weight_kg: Kaas.formatters.AmountFormat.format
     }
 };

var rowFormatter = function(data) {
  delete data.model_lkm_city; //remove this data row
  data.options = "options"; //add options row to
  return data;
};

var init = function () {
  var element = document.querySelector('#cars-table');
  new Kaas.DataGrid({
     element: element,
     plugins: getPlugins(),
      cellFormatters: getCellFormatters(),
      summaryFields: getSummaryFields(),
      rowHandler: rowFormatter,
      statusText: '%d Cars'
  });
};
```
<a name="Kaas/Datagrid+sortHandler"></a>

### kaas/Datagrid.sortHandler : <code>CoreSort</code>
**Kind**: instance property of <code>[Kaas/Datagrid](#Kaas/Datagrid)</code>  
<a name="Kaas/Datagrid+element"></a>

### kaas/Datagrid.element : <code>HTMLTableElement</code> &#124; <code>boolean</code>
**Kind**: instance property of <code>[Kaas/Datagrid](#Kaas/Datagrid)</code>  
<a name="Kaas/Datagrid+yScrollContainer"></a>

### kaas/Datagrid.yScrollContainer : <code>Node</code>
**Kind**: instance property of <code>[Kaas/Datagrid](#Kaas/Datagrid)</code>  
<a name="Kaas/Datagrid+summaryRegister"></a>

### kaas/Datagrid.summaryRegister : <code>DataSummary</code>
**Kind**: instance property of <code>[Kaas/Datagrid](#Kaas/Datagrid)</code>  
<a name="Kaas/Datagrid+summaryFields"></a>

### kaas/Datagrid.summaryFields : <code>Object</code>
**Kind**: instance property of <code>[Kaas/Datagrid](#Kaas/Datagrid)</code>  
**Orivate**:   
<a name="Kaas/Datagrid+reset"></a>

### kaas/Datagrid.reset()
**Kind**: instance method of <code>[Kaas/Datagrid](#Kaas/Datagrid)</code>  
<a name="Kaas/Datagrid+hideColumns"></a>

### kaas/Datagrid.hideColumns(columns)
**Kind**: instance method of <code>[Kaas/Datagrid](#Kaas/Datagrid)</code>  

| Param | Type | Description |
| --- | --- | --- |
| columns | <code>Array</code> | // array of column numbers |

**Example**  
```js
var hiddenColumns = [1,2,3]
myDataGrid.hideColumns(hiddenColumns);
```
<a name="Kaas/Datagrid+updateCellData"></a>

### kaas/Datagrid.updateCellData(cell, data)
**Kind**: instance method of <code>[Kaas/Datagrid](#Kaas/Datagrid)</code>  

| Param | Type |
| --- | --- |
| cell | <code>number</code> | 
| data | <code>HTMLElement</code> &#124; <code>DocumentFragment</code> &#124; <code>String</code> | 

<a name="Kaas/Datagrid+getFormsData"></a>

### kaas/Datagrid.getFormsData() ⇒ <code>Object</code>
**Kind**: instance method of <code>[Kaas/Datagrid](#Kaas/Datagrid)</code>  
**Returns**: <code>Object</code> - //data from edit mode  
<a name="Kaas/Datagrid+enableHeaderSort"></a>

### kaas/Datagrid.enableHeaderSort()
**Kind**: instance method of <code>[Kaas/Datagrid](#Kaas/Datagrid)</code>  
<a name="Kaas/Datagrid+addRows"></a>

### kaas/Datagrid.addRows(json)
**Kind**: instance method of <code>[Kaas/Datagrid](#Kaas/Datagrid)</code>  

| Param | Type | Description |
| --- | --- | --- |
| json | <code>String</code> | //Json result string |

<a name="Kaas/Datagrid+renderText"></a>

### kaas/Datagrid.renderText(text)
**Kind**: instance method of <code>[Kaas/Datagrid](#Kaas/Datagrid)</code>  

| Param | Type |
| --- | --- |
| text | <code>String</code> | 

<a name="Kaas/Datagrid+render"></a>

### kaas/Datagrid.render(force)
**Kind**: instance method of <code>[Kaas/Datagrid](#Kaas/Datagrid)</code>  

| Param | Type |
| --- | --- |
| force | <code>Boolean</code> | 

<a name="Kaas/Datagrid+selectAll"></a>

### kaas/Datagrid.selectAll(checked)
**Kind**: instance method of <code>[Kaas/Datagrid](#Kaas/Datagrid)</code>  

| Param |
| --- |
| checked | 

<a name="Kaas/Datagrid+sort"></a>

### kaas/Datagrid.sort(field, dir)
**Kind**: instance method of <code>[Kaas/Datagrid](#Kaas/Datagrid)</code>  

| Param | Type |
| --- | --- |
| field | <code>number</code> | 
| dir | <code>number</code> | 

<a name="Kaas/Datagrid+getSortSettings"></a>

### kaas/Datagrid.getSortSettings() ⇒ <code>Object</code>
**Kind**: instance method of <code>[Kaas/Datagrid](#Kaas/Datagrid)</code>  
<a name="Kaas/Datagrid+registerPlugin"></a>

### kaas/Datagrid.registerPlugin(plugin)
**Kind**: instance method of <code>[Kaas/Datagrid](#Kaas/Datagrid)</code>  

| Param | Type |
| --- | --- |
| plugin | <code>Plugin</code> | 


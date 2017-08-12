The form definition is sent as an array of objects that could either be a field of a group. 

### Fields
For fields, each object has the following properties to be set:
* `type` - This is the field type. Different types are discussed later in this section. `text`, `single-option`, etc.
* `name` - This is the field name, it will be the key n the formData object returned.
* `label` - The label to be displayed for the field.
* `validation` - The VeeValidate rules for validation/ This might also include the `server:route_name,field_name` validator. For more info please see [VueBridge docs](https://github.com/ianrothmann/VueBridgeJs).
* `options` - An object containing any other field specific options that should be passed to the component. For instance, if the `type` is `text`, it will render a `rw-input` text component, so `hint`, `persistentHint`, `prependIcon` or any other `rw-input` may be specified there. Please remember to use camelCase. You can further specify `s-grid-cell` properties such as `md`, `xs`, `sm` etc. This will mainly be used to position elements next to each other on larger screens.
* `show` - A closure function that receives the formData, containing logic on whether the **field** should be shown, returning a `boolean`.

### Groups
For groups, the following should be set:
* `type:"section"`
* `title` as the section title.
* `instructions` containing completion instructions.
* `show` - A closure function that receives the formData, containing logic on whether the **group** should be shown, returning a `boolean`.
* `inputs` - An array of field objects described above. These are the fields in the section.

```javascript
definition : [
...
 {'type' : 'section','instructions':'Lorem ipsum','title':'About yourself',inputs : [
    //All group components here
 ]},
...
]
```

### Show closure syntax
This is inside a field/group object in a definition array. 
```javascript
 show : (formData)=>{
         return data.mobile!=='1234';
       },
```

### Field types supported

* `options` may contain any `rw-input` [properties](https://github.com/ianrothmann/RocketVueAppFramework/wiki/Input). You can add icons, hints etc.
* To specify a text area, just add `multiline:true` in options

#### Text inputs

```javascript
{
 'type' : 'text', 
 name : 'email', 
 label : 'Email', 
 validation : 'required|email', 
 options : {
   'data-vv-delay':'1000',
   'prepend-icon':'mail',
   'hint':'We hate spam as much as you do',
   persistentHint:true
  }
},
{
 'type' : 'text', 
 name : 'name', 
 label : ' Name', 
 validation : 'required', 
 options : {
   md:6,
   'prepend-icon':
   'person'
  }
},
```

#### Single option selects
Single option selects requires additional parameters:
* `items` - An array of objects containing the items to display
* `idcol` - The key that will be used for the value in the `items` array
* `valuecol` - The key that will be displayed in the select box.
* `options` may contain any `rw-select` [properties](https://github.com/ianrothmann/RocketVueAppFramework/wiki/Selects).

```javascript
 {'type' : 'single-option', 
   name : 'userid', 
   idcol:'userid', 
   valuecol:'name', 
   label : 'Favorite Person', 
   validation : 'required', 
   options : {},
   items:[
           {userid:1,name:'Person 1'},
           {userid:2,name:'Person 2'},
           {userid:3,name:'Person 3'},
           {userid:4,name:'Person 4'},
         ]
},
```
#### Multi-option selects
Multiple option selects requires additional parameters:
* `items` - An array of objects containing the items to display
* `idcol` - The key that will be used for the value in the `items` array
* `valuecol` - The key that will be displayed in the select box.
* `options` may contain any `rw-multi-select` [properties](https://github.com/ianrothmann/RocketVueAppFramework/wiki/Selects).

In order to control a maximum or minimum number of items selected, you may use `min_array_length:[min_num]` or  `max_array_length:[max_num]` in the validation field.

```javascript
 {
  'type' : 'multi-option', 
  name : 'coworkerid', 
  idcol:'userid', 
  valuecol:'name', 
  label : 'Co-workers', 
  validation : 'required|min_array_length:3', 
  options : {},
  items:[
                     {userid:1,name:'Person 1'},
                     {userid:2,name:'Person 2'},
                     {userid:3,name:'Person 3'},
                     {userid:4,name:'Person 4'},
                     {userid:6,name:'Person 6'},
                     {userid:7,name:'Person 7'},
                     {userid:8,name:'Person 8'},
                     {userid:9,name:'Person 9'},
                     {userid:10,name:'Person 10'},
                     {userid:11,name:'Person 11'},
                     {userid:12,name:'Person 12'},
          ]
},
```
#### Single files
* Requires an additional `url` parameter to specify where the upload should go. Remember that the uploads could seamlessly be handled by `RocketUpload`.
* `options` may contain any `rw-multi-file` [properties](https://github.com/ianrothmann/RocketVueAppFramework/wiki/Upload).

```javascript
{
 'type' : 'file', 
 name : 'profilepic', 
 label : 'File',
 url:'multiupload', 
 validation : 'required', 
 options : {}
},
```
#### Multiple files
* Requires an additional `url` parameter to specify where the upload should go. Remember that the uploads could seamlessly be handled by `RocketUpload`. Again use `min_array_length` or `max_Array_length` to validate a min or max number of uploaded items.
* `options` may contain any `rw-multi-file` [properties](https://github.com/ianrothmann/RocketVueAppFramework/wiki/Upload).

```javascript
{
 'type' : 'files',
 name : 'files_example', 
 label : 'Files', 
 url:'multiupload', 
 validation : 'min_array_length:2', 
 options : {}
},
```
#### Single images
* Requires an additional `url` parameter to specify where the upload should go. Remember that the uploads could seamlessly be handled by `RocketUpload`.
* `options` may contain any `rw-multi-file` [properties](https://github.com/ianrothmann/RocketVueAppFramework/wiki/Upload).

```javascript
{
 'type' : 'image', 
 name : 'profilepic', 
 label : 'Profile picture', 
 url:'multiupload', 
 validation : 'required', 
 options : {}
},
```
#### Multiple images
* Requires an additional `url` parameter to specify where the upload should go. Remember that the uploads could seamlessly be handled by `RocketUpload`. Again use `min_array_length` or `max_Array_length` to validate a min or max number of uploaded items.
* `options` may contain any `rw-multi-file` [properties](https://github.com/ianrothmann/RocketVueAppFramework/wiki/Upload).

```javascript
{
 'type' : 'images', 
 name : 'images_example',
 label : 'Images', 
 url:'multiupload', 
 validation : 'min_array_length:2', 
 options : {}
},
```
#### Boolean
It creates a switch by default. You may override the switch by specifying `checkbox:true` in options.
* `options` may contain any `rw-switch` or `rw-checkbox` [properties](https://github.com/ianrothmann/RocketVueAppFramework/wiki/Checkboxes-and-Switches).

```javascript
{
'type' : 'boolean', 
 name : 'tc', 
 label : 'I accept the terms and conditions', 
 validation : 'required', 
 options : {}
},
                
{
 'type' : 'boolean', 
 name : 'tc', 
 label : 'I accept the terms and conditions', 
 validation : 'required',
 options : {checkbox:true}
},
```
#### Date
* The date components have an additional `bindings` key that may be specified. Bindings is an object that could be set to `allowBefore:[fieldName]` or `allowAfter:[fieldName]`. This then enforces a relationship like start and end date, meaning that the start date could not be after the end date and vice versa.
* `options` may contain any `rw-date` [properties](https://github.com/ianrothmann/RocketVueAppFramework/wiki/Date-and-time).

```javascript
{
 'type' : 'date', 
 name : 'startdate', 
 label : 'Start Date', 
 validation : 'required', 
 options : {hint:'Hint here', persistentHint:true},
 bindings: {
   allowBefore:'enddate'
 }
},

{
 'type' : 'date', 
 name : 'enddate', 
 label : 'End Date', 
 validation : 'required', 
 options : {hint:'Hint here', persistentHint:true},
 bindings: {
   allowAfter:'startdate'
 }
},
```
#### Time
* `options` may contain any `rw-time` [properties](https://github.com/ianrothmann/RocketVueAppFramework/wiki/Date-and-time).

```javascript
{
 'type' : 'time', 
 name : 'time', 
 label : 'Time', 
 validation : 'required', 
 options : {hint:'Hint here', persistentHint:true}
},
```
#### Date time
* This type creates date and time fields that have to both be completed for validation to succeed.
* Datetime also supports the above described `bindings` in the object to link different components and force before and after.
* `options` may contain any `rw-datetime` [properties](https://github.com/ianrothmann/RocketVueAppFramework/wiki/Date-and-time).


```javascript
{
 'type' : 'datetime', 
 name : 'datetime', 
 dateLabel : 'Date', 
 timeLabel : 'Time', 
 validation : 'required', 
 options : {}
},
```

### S-Grid in Options
The following s-grid classes could be specified in any field's options object: 
* Sizing classes `xs`, `sm`, `md`, `lg`, `xl`.
* Offset classes `offset-xs`, `offset-sm`, `offset-md`, `offset-lg`, `offset-xl`

For more information, please see [s-grid-cell documentation](https://github.com/ianrothmann/sGridVue)

#### Examples
This one positions the field on the right on medium screens and larger.

```javascript
options:{
  md : 6,
  offset-md: 6
}
```

This one would limit the size to 2/3 of the screen on small screens, half on medium or larger. `xs` screens would be 10/12 sized.
```javascript
options:{
  md : 6,
  sm : 8,
  xs : 10
}
```

### VeeValidate data properties in options
You may also specify any `v-validate` properties, such as `data-vv-delay` in the options object.
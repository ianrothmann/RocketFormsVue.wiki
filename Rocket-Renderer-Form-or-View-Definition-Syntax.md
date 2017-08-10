The form definition is sent as an array of objects that could either be a field of a group. 

### Fields
For fields, each object has the following properties to be set:
* `type` - This is the field type. Different types are discussed later in this section. `text`, `single-option`, etc.
* `name` - This is the field name, it will be the key n the formData object returned.
* `label` - The label to be displayed for the field.
* `validation` - The VeeValidate rules for validation/ This might also include the `server:validator_name` validator.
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

#### Text inputs

```javascript
 {'type' : 'text', name : 'email', label : 'Email', validation : 'required|email', options : {'data-vv-delay':'1000','prepend-icon':'mail','hint':'We hate spam as much as you do',persistentHint:true}},
 {'type' : 'text', name : 'name', label : ' Name', validation : 'required', options : {md:6,'prepend-icon':'person'}},
```

#### Single option selects
Single option selects requires additional parameters:
* `items` - An array of objects containing the items to display
* `idcol` - The key that will be used for the value in the `items` array
* `valuecol` - The key that will be displayed in the select box.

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
         ]},
```
#### Multi-option selects
```javascript

```
#### Single files
```javascript

```
#### Multiple files
```javascript

```
#### Boolean
```javascript

```
#### Date
```javascript

```
#### Time
```javascript

```
#### Date time
```javascript

```

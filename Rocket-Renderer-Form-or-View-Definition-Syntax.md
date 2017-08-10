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

### Show function example
This is inside a field/group object in a definition array. 

### Field types supported

#### Text inputs

#### Single option selects

#### Multi-option selects

#### Single files

#### Multiple files

#### Boolean

#### Date

#### Time

#### Date time



```javascript
 show : (formData)=>{
         return data.mobile!=='1234';
       },
```
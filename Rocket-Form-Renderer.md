## Basic usage
The renderer can handle its own submission and cancel buttons and validation (internal). It could also be configured to not trigger its own submission, which would then require submission to be triggered externally.

This is example is for internal submission handling.

The renderer needs to receive:
* A form definition array
* Optional form data in `v-model` typically for edit operation
* An id, that is used to identify the renderer for external validation or submission triggers etc.
* Optional text for the submit button. This embeds a  submit button below the form that submits and triggers `@valid` or `@invalid`
* Optional text for the cancel button, this adds a cancel button and triggers the `@cancel` event.

```html
<rocket-form-renderer 
  id="form1" 
  :definition="def" 
  v-model="formData" 
  @valid="validForm($event)" 
  @invalid="invalidForm($event)" 
  submit-button="Submit" 
  cancel-button="Cancel" 
  @cancel="formCancel()">
</rocket-form-renderer>
```

```javascript
data : {
  def : [...discussed next...]
  formData : {
    name : 'Ian'
  }
```

## Definition Array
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
## Events

The following events are available

* `@valid` - Triggers after validation is successful. For internal and external submit buttons. It sends the `formData` to the event handler `handler(formData)=>{}`.
* `@invalid` - Triggers when validation fails. For internal and external submit buttons. It sends the `formData` to the event handler `handler(formData)=>{}`.
* `@change` - Triggers each time a user changes any field in the form. This gives you a real time view of the formData object. It sends the `formData` to the event handler `handler(formData)=>{}`.
* `@input` - User for v-model. It also triggers when validation succeeds.

## External submission
To use external submission: 
* Don't specify `submit-button` and `cancel-button`.
* Specify an `id` property for the form
* On the external submission button, trigger validation.
* Do something on form valid or form invalid - It still handles its own display of validation errors.

For example:
```html
<rocket-form-renderer 
 id="form1" 
 :definition="def" 
 v-model="formData" 
 @valid="validForm($event)" 
 @invalid="invalidForm($event)" 
>
</rocket-form-renderer>
<rw-btn @click="submitForm()">Submit</rw-btn>
```

```javascript
data : {
  def : [...discussed next...]
  formData : {
    name : 'Ian'
  },
methods : {
            submitForm(){
                RocketEventHub.validate('form1');
            },
            validForm(data){
                //Form is valid, do something with data
                console.log(data);
            },
            invalidForm(data){
                //Form is invalid
                console.log(data);
            }
        }
```

## Scoped slots
Scoped slots could be used to include ANY custom code anywhere in the form. This is a 2 step process:
* Include a type `scoped-slot` as part of the form definition array and give it a `name`.
* Add the scoped slot inside the renderer in a template tag, referring to the provided name in the `slot` field. 

```javascript
definition : [
  ...
    {'type' : 'scoped-slot', name : 'displaydata'},
  ...
]
```

```html
 <rocket-form-renderer :definition="def" v-model="data">
                    <template scope="data" slot="displaydata">
                        <code>{{data}}</code> <!-- You can do anything here -->
                    </template>
 </rocket-form-renderer>
```

`scope="data"` receives the formData object in its current state. You may use it to display anything, like charts etc. In this case it is used to print the data object between `code` tags.

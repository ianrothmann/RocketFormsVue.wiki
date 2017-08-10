## Basic usage
The renderer can handle its own submission and cancel buttons and validation (internal). It could also be configured to not trigger its own submission, which would then require submission to be triggered externally.

This is example is for internal submission handling.

The renderer needs to receive:
* A form definition object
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

## Definition Object

## Events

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



## Modifiers

## Scoped slots
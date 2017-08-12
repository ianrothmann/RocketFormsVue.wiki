## Introduction
The form builder api is a fluent javascript api that is syntactic sugar round the [renderer definition syntax](https://github.com/ianrothmann/RocketFormsVue/wiki/Rocket-Renderer-Form-or-View-Definition-Syntax) to make it easier to define `rocket-form-renderer` or `rocket-view-renderer` definitions.

Inside any Vue component, get the builder object

```javascript
const builder=this.$rf.builder;
```

The form definition is an array of field definition objects. The builder could be used to generate these definition objects. For instance:

```javascript
const builder=this.$rf.builder;
 let def=[
           builder.text('name','Name'),
           builder.text('email','Email')
 ];
```
The resulting definition is one that complies to the [renderer definition syntax](https://github.com/ianrothmann/RocketFormsVue/wiki/Rocket-Renderer-Form-or-View-Definition-Syntax).

## Builder methods

The following methods (field types) are available on the builder object:
* `section` to generate a new section with title and instructions on the form.
* `text` to generate a `rw-input`.
* `password` to generate a `rw-input` as type password.
* `longText` to generate a `rw-input` with multiple rows.
* `singleOption` to generate a `rw-select` or radio button group (for items less than 4).
* `multiOption` to generate a `rw-select` with multiple values that may be selected or check button group (for items less than 4).
* `file` to generate a `rw-multi-file` that accepts one file.
* `files` to generate a `rw-multi-file` that accepts multiple files.
* `image` to generate a `rw-multi-file` that accepts an image.
* `images` to generate a `rw-multi-file` that accepts multiple images.
* `bool` to generate a `rw-switch`.
* `check` to generate a `rw-checkbox`.

For example:

```javascript
const builder=this.$rf.builder;
 let def=[
           builder.text('name','Name'),
           builder.password('email','Email')
etc..
 ];
```

## Validation methods
These methods define validation on all field types (except sections):
* `.withValidation(veeValidators)` to add validators in [VeeValidate](http://vee-validate.logaretm.com/rules.html#available-validations) style. For example `'required|email'`. **All fields are required by default**. Also note that adding validators clears any previously set validators.
* `.withoutValidation()` to clear validation on the field.
* `.withValidationDelay(ms)` to debounce a number of milliseconds before validating.
* `.withValidationLabel(val)` to add a different validation label.

Example:

```javascript
let def=[
           builder.text('name','Name').withoutValidation(),
           builder.text('email','Email').withValidation('required|email');
etc..
 ];
```

## Display Logic
You can use `.onlyShowWhen(closure)` to set display logic. The closure receives the formData in its current state, and should return a `boolean` (show=true, hide=false).

Example:

```javascript
let def=[
           builder.text('name','Name'),
           builder.text('email','Email').onlyShowWhen((data)=>{
                    return data.name==='Ian';
                });
etc..
 ];
```

## S-grid methods
These S-grid methods are available on all field types:
* `xs(size_number)` 
* `sm(size_number)` 
* `md(size_number)` 
* `lg(size_number)` 
* `xl(size_number)` 

The following offset functions are available:
* `offsetXs(size_number)` 
* `offsetSm(size_number)` 
* `offsetMd(size_number)` 
* `offsetLg(size_number)` 
* `offsetXl(size_number)` 

### Example

```javascript
let def=[
           builder.text('name','Name').md(6).xs(10),
           builder.text('email','Email').offsetLg(2).md(6)
etc..
 ];
```

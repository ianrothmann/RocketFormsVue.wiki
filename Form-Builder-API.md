## Introduction
The form builder api is a fluent javascript api that is syntactic sugar round the [renderer definition syntax](https://github.com/ianrothmann/RocketFormsVue/wiki/Rocket-Renderer-Form-or-View-Definition-Syntax) to make it easier to define `rocket-form-renderer` or `rocket-view-renderer` definitions.

**Please see the complete example at the bottom of the page**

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
* `slot` to register your scoped slot.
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

## Field types

### Text
Constructs with `text(fieldName,label)`. The following methods are available:
* `.withHint(val)`
* `.withPersistentHint(val)`
* `.withIcon(val)` - This prepends the icon
* `.withIconAppended(val)`
* `.withPrefix(val)`
* `.withSuffix(val)`

```javascript
builder.text('fieldName','label')
       .withPersistentHint('Hint Here')
       .withIcon('person')
       .withSuffix(val);
```

### Password
Constructs with `password(fieldName,label)`. The following methods are available:
* `.withHint(val)`
* `.withPersistentHint(val)`
* `.withIcon(val)` - This prepends the icon
* `.withIconAppended(val)`
* `.withPrefix(val)`
* `.withSuffix(val)`

```javascript
builder.password('fieldName','label')
       .withIcon('lock');
```

### Long Text
Constructs with `longText(fieldName,label)`. The following methods are available:
* `.withRows(numberOfRows)`
* `.withHint(val)`
* `.withPersistentHint(val)`
* `.withIcon(val)` - This prepends the icon
* `.withIconAppended(val)`
* `.withPrefix(val)`
* `.withSuffix(val)`

```javascript
builder.longText('fieldName','label')
       .withRows(4)
       .withIcon('lock');
```

### Single Option
Constructs with `singleOption(fieldName,label)`. The following methods are available:
* `.withItems(valueArr)` - Array containing selectable value objects.
* `.identifiedBy(idcol,valuecol)` - The object keys in the items array. By default `id,text`.
* `.withHint(val)`
* `.withPersistentHint(val)`
* `.withIcon(val)` - This prepends the icon
* `.withIconAppended(val)`

```javascript
builder.singleOption('fieldName','label')
       .withItems([{roleid:1,name:'Super'},{roleid:2,name:'Normal'}])
       .identifiedBy('roleid','name')
       .withIcon('lock');
```

**Rocket form renderer inserts a `rw-select` when there are more than 2 items and a radio group if there are less**

**A search box is automatically added if there are more than 10 items**

### Multi Option
Constructs with `multiOption(fieldName,label)`. The following methods are available:
* `.withItems(valueArr)` - Array containing selectable value objects.
* `.identifiedBy(idcol,valuecol)` - The object keys in the items array. By default `id,text`.
* `.withHint(val)`
* `.withPersistentHint(val)`
* `.withIcon(val)` - This prepends the icon
* `.withIconAppended(val)`

```javascript
builder.multiOption('fieldName','label')
       .withItems([{roleid:1,name:'Super'},{roleid:2,name:'Normal'}])
       .identifiedBy('roleid','name')
       .withIcon('lock');
```

**A search box is automatically added if there are more than 10 items**

### Date
Constructs with `date(fieldName,label)`. The following methods are available:
* `.withHint(val)`
* `.withPersistentHint(val)`
* `.withIcon(val)` - This prepends the icon
* `.withIconAppended(val)`
* `.allowBefore('2017-01-01')` - Only allow values before specified date
* `.allowAfter('2017-01-01')` - Only allow values afterspecified date
* `.allowedDates(dateFuncOrArrOrObj)` - Please see [Vuetify documentation](https://vuetifyjs.com/components/pickers) on allowedDates.
* `.bindToAllowBefore('fieldName')` - Only allow values before specified date in another field in this definition.
* `.bindToAllowAfter('fieldName')` - Only allow values after specified date in another field in this definition.
### Time
Constructs with `time(fieldName,label)`. The following methods are available:
* `.withHint(val)`
* `.withPersistentHint(val)`
* `.withIcon(val)` - This prepends the icon
* `.withIconAppended(val)`

### Datetime
Constructs with `dateTime(fieldName,dateLabel,timeLabel)`. The following methods are available:
* `.withHint(val)`
* `.withPersistentHint(val)`
* `.withIcon(val)` - This prepends the icon
* `.withIconAppended(val)`
* `.allowBefore('2017-01-01')` - Only allow values before specified date
* `.allowAfter('2017-01-01')` - Only allow values afterspecified date
* `.allowedDates(dateFuncOrArrOrObj)` - Please see [Vuetify documentation](https://vuetifyjs.com/components/pickers) on allowedDates.
* `.bindToAllowBefore('fieldName')` - Only allow values before specified date in another field in this definition.
* `.bindToAllowAfter('fieldName')` - Only allow values after specified date in another field in this definition.


### File
* `to(url)` - This sets the upload endpoint.  Remember that the uploads could seamlessly be handled by `RocketUpload` in which case a laravel route could be specified.

```javascript
builder.images('fieldName','label')
       .to('/upload');
```

### Files
* `to(url)` - This sets the upload endpoint.  Remember that the uploads could seamlessly be handled by `RocketUpload` in which case a laravel route could be specified.

```javascript
builder.images('fieldName','label')
       .to('/upload')
       .addValidation('required|max_array_length:4|min_array_length:2')
```

**Use `min_array_length:num` or `max_array_length:num` to validate a min or max number of uploaded items.** This example forces between 2 and 4 files.

### Image
* `to(url)` - This sets the upload endpoint.  Remember that the uploads could seamlessly be handled by `RocketUpload` in which case a laravel route could be specified.

```javascript
builder.images('fieldName','label')
       .to('/upload');
```

### Images
Constructs with `images(fieldName,label)`. The following methods are available:
* `to(url)` - This sets the upload endpoint.  Remember that the uploads could seamlessly be handled by `RocketUpload` in which case a laravel route could be specified.

```javascript
builder.images('fieldName','label')
       .to('/upload')
       .addValidation('required|min_array_length:2')
```

**Use `min_array_length:num` or `max_array_length:num` to validate a min or max number of uploaded items.**


### Switch
Constructs with `bool(fieldName,label)`.

### Single Checkbox
Constructs with `check(fieldName,label)`.

## Scoped slots
You may register your scoped slot by using `.slot('slotname')`. You can then put your slot content inside the renderer. The template receives the formData in its current state as `data` in the scope.

For example:
```html
<rocket-form-renderer :definition="def" ...>
    <template scope="data" slot="displaydata">
        <code>@{{data}}</code>
    </template>
</rocket-form-renderer>
```

```javascript
def:[
... 
builder.slot('displaydata')
...
]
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

## Other Options
Any other component specific options may be added with `.withOption(key,value)`. Please read 
 [renderer definition syntax](https://github.com/ianrothmann/RocketFormsVue/wiki/Rocket-Renderer-Form-or-View-Definition-Syntax) for more information.

# Complete example

```javascript
 const builder=this.$rf.builder;
            let def=[
                builder.text('name','Name'),
                builder.text('email','Email'),
                builder.password('pwd','Password'),
                builder.singleOption('typeid','User type').withItems([{id:1,text:'Super'},{id:2,text:'Normal'}]).identifiedBy('id','text'),
                builder.section('About Yourself').withFields([
                    builder.date('fromdate'),
                    builder.time('startsat'),
                ]).onlyShowWhen((data)=>{
                    return data.name==='Ian';
                }),

            ];


            let data={
                name : 'Ian Rothmann',
                email : 'ian@example.com1'
            };

            this.$formDialog('Register','Please enter your <strong>registration</strong> details',def,data,'40%',true).then((response)=>{
                if(response.valid){
                    this.$dialog('Hallo '+response.data.name,'We will email you at: '+response.data.email);
                    console.log(response.data);
                }else{
                   // this.$dialog('Sorry','We are sorry that you clicked '+response.btn);
                }
            });
```

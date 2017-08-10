## Basic usage
The renderer can display a record given a rocket form definition.

The renderer needs to receive:
* A form definition array
* Form data in `v-model` or `:value`

```html
<rocket-view-renderer 
  :definition="def" 
  v-model="formData" 
>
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
[This wiki page is dedicated](https://github.com/ianrothmann/RocketFormsVue/wiki/Rocket-Renderer-Form-or-View-Definition-Syntax) to the definition array syntax.

Please note that the view renderer also takes a rocket form renderer definition.

## Scoped slots
Scoped slots could be used to include ANY custom code anywhere in the view. This is a 2 step process:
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
 <rocket-view-renderer :definition="def" v-model="data">
                    <template scope="data" slot="displaydata">
                        <code>{{data}}</code> <!-- You can do anything here -->
                    </template>
 </rocket-view-renderer>
```

`scope="data"` receives the record that was injected with `:value` or `v-model`. You may use it to display anything, like charts etc. In this case it is used to print the data object between `code` tags.

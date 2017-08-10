Welcome to the RocketFormsVue wiki!

There are `form` components and `view` components available.

Form components are used for add and edit operations. View components are used to display a single record on a page.

## Form
Rocket forms consist of the following components:

* `rocket-form-renderer` - Receives a json object as definition and renders a form from there. It has events for when the form was submitted and validated and returns the data object.
* `rocket-form` - Implements `rocket-form-renderer` for the RocketData provider in Laravel. It takes a record id and a definition route and handles all save operations with the back-end.

## View

## Integrated view and edit

## Delete
Additionally, there is a delete component available called `rocket-delete`, it shows a confirmation dialog and handles the delete server side. It requires a RocketData route as input and a record id.
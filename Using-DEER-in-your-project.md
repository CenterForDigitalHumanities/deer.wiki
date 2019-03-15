To add DEER functionality to your page, include your local file or add a release into your `<head>` or `<body>`. Use `deer-render` for read only displays and `deer-record` if you would like to include data entry.

```html
<script src="//:rawgit.whatevs.com/releases/0.1/deer-render.js" module></script>
<script src="//:rawgit.whatevs.com/releases/0.1/deer-record.js" module></script>
```

## Render an Entity

Wherever you would like to include an entity on your page, define the container with a `<deer-view>` element or by adding the class `deer-view`. Include the URL of the desired entity and the name of any preferred template.

```html
<deer-view class="deer-view" deer-id="https://example.com/id/001" deer-template="person"></deer-view>
```

* `deer-id` Without the location of the entity, the container will display an error.
* `deer-template` Add the name of a custom template to replace the default template when rendered. ([read about templates](templates))

## Create an Entity

Enabling the creation of new entities is as simple as letting DEER know you want to do so. Once the `deer-record.js` script is loaded, it will look for `<form>` elements with `deer-type` attributes. The `onsubmit` for these `<form>`s will be overwritten with the DEER form handler. A new entity will be created with the `@type` and each tagged `<input>`, `<select>`, and `<textarea>` becoming Web Annotations targeting it with descriptive annotations.

```html
<form deer-type="Thing" deer-context="http://schema.org">
    <label>Label:</label>
    <input type="text" deer-key="name" id="form1">
    <input type="hidden" deer-key="creator" id="form2">
    <input type="date" deer-key="date" id="form3">
    <select id="form4" onclick="someLocalAction(this)">
        <option>Example choice</option>
        <option>Unknown to DEER</option>
        <option>Use as usual</option>
    </select>
    <textarea deer-key="description" id="form5"></textarea>
    <input type="submit">
</form>
```

* `deer-type` This is the `@type` that will be associated with the entity saved into the Rerum database. Without a value here, the entire `form` will be ignored by DEER.
* `deer-context` A useful value to attach to JSON-LD objects. Any value on the `<form>` will be written to all the annotations within. Attach more `@context` values individually by including this attribute on the form elements as well.
* `deer-key` Each form element (`input`, `select`, `textarea`, `datalist`) will be written into the Rerum database. ([read about annotations](annotations))

The normal behavior for creating a new entity will announce the creation with a ([`deer-created` Event](Events in DEER)) and update the DOM so that the resulting form matches the example below. In addition to throwing errors, complications will also be announced with a ([`deer-error` Event](Events in DEER)).

## Update an Entity or Annotation

To write an update instead of 
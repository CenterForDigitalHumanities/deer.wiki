To add DEER functionality to your page, include your local file or add a release into your `<head>` or `<body>`. Use `deer-render` for read only displays and `deer-record` if you would like to include data entry.

```html
<script src="//:rawgit.whatevs.com/releases/0.1/deer-render.js" type="module"></script>
<script src="//:rawgit.whatevs.com/releases/0.1/deer-record.js" type="module"></script>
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
    <input type="hidden" deer-key="creator" value="Agent1" id="form2">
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
* `deer-key` Each form element's `.value` (`input`, `select`, `textarea`, `datalist`) will be written into the Rerum database. ([read about annotations](annotations))

The normal behavior for creating a new entity will announce the creation with a [`deer-created` Event](Events-in-DEER) and update the DOM so that the resulting form matches the example below. In addition to throwing errors, complications will also be announced with a [`deer-error` Event](Events-in-DEER).

## Update an Entity or Annotation

To write an update instead of creating a new object, include the `deer-id` attribute on the element you wish to update. If there is no `deer-id` set on the form itself, DEER will not look for them on the annotations within, unless someone can offer a case for this. If the previous state for any new Entity or Annotation is available, it should always be referenced to maintain the integrity of the version history.

```html
<form deer-type="Thing" deer-context="http://schema.org" deer-id="http://store.rerum.io/id/example">
    <label>Label:</label>
    <input type="text" deer-key="name" id="form1" deer-id="http://store.rerum.io/id/example">
    <input type="hidden" deer-key="creator" id="form2" deer-id="http://store.rerum.io/id/annotation1">
    <input type="date" deer-key="date" id="form3" deer-id="http://store.rerum.io/id/annotation2">
    <select id="form4" onclick="someLocalAction(this)">
        <option>Example choice</option>
        <option>Unknown to DEER</option>
        <option>Use as usual</option>
    </select>
    <textarea deer-key="description" id="form5" deer-id="http://store.rerum.io/id/annotation3"></textarea>
    <input type="submit">
</form>
```

* `deer-id` This is the `@id` of the object represented in this element. On a form, this is the entity being described. On a form input element, this is the URI of the annotation that has applied this entity. After a create or update action, these values will be changed. If an application is generating this form, care should be taken to include the source of the annotations. In `deer-render`, this is the `deer-source` attribute.

Normal behavior for an update will update all annotations with a `deer-id` attribute and create new annotations when it is missing. All annotations will target the provided value on the form. If there is any need to extend the `target` (for example, a hash fragment selector), include an additional `deer-target` attribute which will be appended to the end.
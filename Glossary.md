Terms for adding customizations to a DEER page. These are the defaults in `deer-config.js` which may be customized to suit your application.

## Elements

### deer-view

This element is observed for changes to the [`deer-id`](#deer-id) or [`deer-list`](#deer-list) attributes.
A [`deer-template`](#deer-template) may be specified. This behavior can be applied to any element using the [`.deer-view`](#deer-view-1) class as well.

### deer-form

This element allows for embedded `<form>` behavior without breaking the HTML. The [`deer-type`](#deer-type) attribute is required. 
The `onsubmit` behavior creates an new digital URI for the entity being created (below) and annotates the properties within the form onto the new entity. ([more about forms](Using-DEER-in-your-project#update-an-entity-or-annotation))

```json
{
  "@id": "http://store.rerum.io/v1/id/new",
  "@type": "deer-type (from <form>)",
  "name": "label, name, title as guessable"
}
```

To improve the usefulness of these entities, use a full path [`deer-type`](#deer-type) or/and [`deer-context`](#deer-context) attributes. Adding a [`deer-id`](#deer-id) to the `<form>` and `<input>`s changes the behavior from create to update.

## Attributes

### deer-id

Add this attribute to any element to connect it to some existing entity by URI. The expectation is that the URI is resolvable to a JSON-LD representation of the entity, but some applications may not require this.
On a [`deer-form`](#deer-form) or [`<input[deer-key]>`](#deer-key), this changes the action from create to update.
On a [`deer-view`](#deer-view), this is the entity that is constructed and rendered.

### deer-context

On a [`deer-form`](#deer-form) or [`<input[deer-key]>`](#deer-key), this serves as a reference to the `@context` of the entity or annotation to which it relates.

### deer-type

This attribute is required on a [`deer-form`](#deer-form) and will be recorded on the digital anchor for created entities.

### deer-key

Within a [`deer-form`](#deer-form), each `<input>`, `<textarea>`, and `<select>` with a `deer-key` attribute will be saved as an annotation that asserts the property onto the entity referenced in the `<form>`.

### deer-source

In many templates, the original location of the annotation which asserts a specific property is recorded in the DOM as the `deer-source` attribute, to make it available to other application logic.

### nv-evidence

In many templates, the evidence for the assertion of a specific property is recorded in the DOM as the `nv-evidence` attribute, to make it available to other application logic.

### deer-link

In any rendering, adding the `deer-link` to the container provides a base URL for the click events on items with [`deer-id`](#deer-id). The expected result is a link to the page identified with the `deer-id` as the hash. From within your application, you may capture the hash on page load to update the `deer-id` of a main `deer-view` element.
([more about forms](Using-DEER-in-your-project#update-an-entity-or-annotation))

### deer-listening

On a `deer-view` container, this attaches a watcher for click and custom [events](Events-in-DEER) that will force a redraw on the referenced entity. The most regular use case for this is perhaps showing detail for an item selected from a list or updating several templates with a single item change.

### deer-template

On a `deer-view` container, this renders the entity. There are a few [built-in templates](Extending-DEER-with-Templates), but the list is easy to extend. Updating the `deer-template` attribute will redraw the contents of the container element.

### deer-list

For static list-type entities, the `deer-list` attribute identifies the property that contains the array of resources to be rendered. While this is typically for list containers, it could be used in other ways for custom templates, if desired.

### deer-collection

For dynamic list-type entities, the `deer-collection` attribute identifies the `targetCollection` used to aggregate entities to be rendered. While this is typically for list containers, it could be used in other ways for custom templates, if desired.

## Classes

### .deer-view

This element is observed for changes to the [`deer-id`](#deer-id) or [`deer-list`](#deer-list) attributes.
A [`deer-template`](#deer-template) may be specified. This behavior matches that applied to the [`deer-view`](#deer-view) element.
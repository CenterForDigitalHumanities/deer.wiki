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


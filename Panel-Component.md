## JSON Schema
The JSON Schema definition for this component is defined as follows.

### Core Properties
This component uses the core properties defined within the [Common Parameters](https://github.com/formio/formio.js/wiki/Components-JSON-Schema#common-parameters) section.

### Specific Properties

| Property | Description | Value | Required | Default |
|----------|-------------|-------|----------|---------|
| title | The title of the panel | Any ```string``` | ```false``` | |
| theme | Any valid [Bootstrap Panel Theme](http://getbootstrap.com/components/#panels-alternatives) | One of ```default```, ```primary```, ```success```, ```info```, ```warning```, ```danger``` | ```false``` | ```default``` |
| components | An array of components that are within this panel. | Array of Components | ```true``` | [] |
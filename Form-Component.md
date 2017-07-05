## JSON Schema
The JSON Schema definition for this component is defined as follows.

### Core Properties
This component uses the core properties defined within the [Common Parameters](https://github.com/formio/formio.js/wiki/Components-JSON-Schema#common-parameters) section.

### Specific Properties

| Property | Description | Value | Required | Default |
|----------|-------------|-------|----------|---------|
| src | The URL of the form that should be loaded within this component. | A url of the JSON form. | ```false``` | |
| reference | If the values saved should be a reference to the actual data object where if the underlying submission is changed, then this record is changed as well. | ```boolean``` | ```false``` | ```false``` |
| form | The Form ID of the form to load. This can be used instead of using the ```src``` parameter | Form ID | ```false``` | |
| path | The relative path of the form to load. This can be used instead of using the ```form``` parameter. | Relative path url | ```false``` | |
## JSON Schema
The JSON Schema definition for this component is defined as follows.

### Core Properties
This component uses the core properties defined within the [Common Parameters](https://github.com/formio/formio.js/wiki/Components-JSON-Schema#common-parameters) section.

### Specific Properties

| Property | Description | Value | Required | Default |
|----------|-------------|-------|----------|---------|
| values | An array of value objects | Array of value objects, where each item in the array has the following properties. <ul><li><strong>label</strong> - The label to show for this value</li><li><strong>value</strong> - The value of this radio input</li></ul> | ```true``` | [] |
| inline | Determines if the selectboxes should be shown inline (horizontally) | ```boolean``` | ```false``` | ```false``` |
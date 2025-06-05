
For updated documentation on the Select Box component, refer to the Form.io [User Guide](https://help.form.io/userguide/form-building/form-components/form-components#select-box).

## JSON Schema
The JSON Schema definition for this component is defined as follows.

```javascript
{
  "label": "Select Boxes",
  "optionsLabelPosition": "right",
  "tableView": false,
  "defaultValue": {
    "a": false,
    "b": false,
    "c": false
  },
  "values": [
    {
      "label": "A",
      "value": "a",
      "shortcut": ""
    },
    {
      "label": "B",
      "value": "b",
      "shortcut": ""
    },
    {
      "label": "C",
      "value": "c",
      "shortcut": ""
    }
  ],
  "key": "selectBoxes",
  "type": "selectboxes",
  "input": true,
  "inputType": "checkbox"
}
```

### Core Properties
This component uses the core properties defined within the [Common Parameters](https://github.com/formio/formio.js/wiki/Components-JSON-Schema#common-parameters) section.

### Specific Properties

| Property | Description | Value | Required | Default |
|----------|-------------|-------|----------|---------|
| values | An array of value objects | Array of value objects, where each item in the array has the following properties. <ul><li><strong>label</strong> - The label to show for this value</li><li><strong>value</strong> - The value of this radio input</li></ul> | ```true``` | [] |
| inline | Determines if the selectboxes should be shown inline (horizontally) | ```boolean``` | ```false``` | ```false``` |
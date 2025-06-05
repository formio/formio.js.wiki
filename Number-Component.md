For updated documentation on the Number component, refer to the Form.io [User Guide](https://help.form.io/userguide/form-building/form-components/form-components#number).

## JSON Schema
The JSON Schema definition for this component is defined as follows.

```javascript
{
  "label": "Number",
  "mask": false,
  "tableView": false,
  "delimiter": false,
  "requireDecimal": false,
  "inputFormat": "plain",
  "truncateMultipleSpaces": false,
  "key": "number1",
  "type": "number",
  "input": true
}
```

### Core Properties
This component uses the core properties defined within the [Common Parameters](https://github.com/formio/formio.js/wiki/Components-JSON-Schema#common-parameters) section.

### Specific Properties

| Property | Description | Value | Required | Default |
|----------|-------------|-------|----------|---------|
| validate.min | The minimum value this number could be | Any number | ```false``` | |
| validate.max | The maximum value this number could be | Any number | ```false``` | |
| validate.step | The granularity of this number input | Any number | ```false``` | ```any``` |
| validate.integer | If this number should be an integer | boolean | ```false``` | |
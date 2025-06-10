
For updated help on the Email component, refer to the Form.io [User Guide](https://help.form.io/userguide/form-building/form-components/advanced-components#email)

## JSON Schema
The JSON Schema definition for this component is defined as follows.

```json
{
  "label": "Email",
  "tableView": true,
  "key": "email",
  "type": "email",
  "input": true
}
```

### Core Properties
This component uses the core properties defined within the [Common Parameters](https://github.com/formio/formio.js/wiki/Components-JSON-Schema#common-parameters) section.

### Specific Properties

| Property | Description | Value | Required | Default |
|----------|-------------|-------|----------|---------|
| kickbox.enabled | If the Kickbox validation should be enabled for this email input | boolean | ```false``` | ```false``` |
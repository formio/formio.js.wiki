
For the updated documentation on the Content component, refer to the Form.io [User Guide](https://help.form.io/userguide/form-building/form-components/layout-components#content).

## JSON Schema
The JSON Schema definition for this component is defined as follows.

```json
{
  "label": "Content",
  "refreshOnChange": false,
  "key": "content1",
  "type": "content",
  "input": false,
  "tableView": false
}
```

### Core Properties
This component uses the core properties defined within the [Common Parameters](https://github.com/formio/formio.js/wiki/Components-JSON-Schema#common-parameters) section.

### Specific Properties

| Property | Description | Value | Required | Default |
|----------|-------------|-------|----------|---------|
| html | The HTML contents of this component | Any HTML ```string``` | ```true``` | |

### Sanitize Configuration
In order to allow specific tags and attr in the content component, please see [Sanitize Configuration](https://github.com/formio/formio.js/wiki/Form-Sanitize-Config)
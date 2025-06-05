
For the updated documentation on the Container component, refer to the Form.io [User Guide](https://help.form.io/userguide/form-building/form-components/data-components#container).

## JSON Schema
The JSON Schema definition for this component is defined as follows.

```json
{
  "label": "Container",
  "tableView": false,
  "key": "container",
  "type": "container",
  "input": true,
  "components": []
}
```

The data map for the component is defined as follows, where _userInformation_ is the Container key:

```
{
 data: {
    userInformation {  
      firstName: “Joe”,
      lastName: “Smith”,
      email: "joe@example.com"
    }
  }
}
```

### Core Properties
This component uses the core properties defined within the [Common Parameters](https://github.com/formio/formio.js/wiki/Components-JSON-Schema#common-parameters) section.

### Specific Properties

| Property | Description | Value | Required | Default |
|----------|-------------|-------|----------|---------|
| tree | Determines if the Validation should be performed within this component | ```true``` | ```false``` | ```true``` |
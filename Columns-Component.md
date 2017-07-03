## JSON Schema
The JSON Schema definition for this component is defined as follows.

### Core Properties
This component uses the core properties defined within the [Common Parameters](https://github.com/formio/formio.js/wiki/Components-JSON-Schema#common-parameters) section.

### Specific Properties

| Property | Description | Value | Required | Default |
|----------|-------------|-------|----------|---------|
| columns | The columns configuration and components. | This is an array of Column Configurations defined below. | ```true``` | see below |

### Column Configuration
The columns definition is defined as an array of column configurations. For example, lets say you have 3 different columns, your schema may look like the following.

```json
{
  "type": "columns",
  "components": [
    {
      ... COLUMN CONFIGURATION ...
    },
    {
      ... COLUMN CONFIGURATION ...
    },
    {
      ... COLUMN CONFIGURATION ...
    }
  ]
}
```
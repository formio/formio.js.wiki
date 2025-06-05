For for updated documentation on the TextArea component, review the Form.io [User Guide](https://help.form.io/userguide/form-building/form-components/form-components#text-area).

## JSON Schema
The JSON Schema definition for this component is defined as follows.

```javascript
{
  "label": "Text Area",
  "autoExpand": false,
  "tableView": true,
  "key": "textArea",
  "type": "textarea",
  "input": true
}
```

### Core Properties
This component uses the core properties defined within the [Common Parameters](https://github.com/formio/formio.js/wiki/Components-JSON-Schema#common-parameters) section.

### Specific Properties

| Property | Description | Value | Required | Default |
|----------|-------------|-------|----------|---------|
| rows | How many rows this text area should contain. | Any ```integer``` | ```true``` | 3 |
| wysiwyg | Determines if this text area should attach a wysiwyg editor. | ```true``` for default wysiwyg configuration, or a JSON object of the wysiwyg settings. | ```false``` | false |

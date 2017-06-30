All forms rendered within the Form.io platform are done through the use of a JSON Schema. This schema is used to tell the renderer how to render the form, but also provides a way for the API to automatically be generated to support the form. This documentation provides detailed specification over the structure of the Form JSON Schema, in addition to all components that can be rendered within a Form.

## Form JSON
Every form defined within Form.io starts with the Form Definition. This describes the properties of the form itself, such as the display type of the form, the type of form, title, path, etc. For example, the following schema describes a form wizard called **Registration**.

```json
{
  "title": "Registration",
  "name": "registration",
  "path": "register",
  "type": "form",
  "display": "wizard",
  "components": [...]
}
```

There are many more properties that can be defined, which are defined as follows.

| Property | Description | Value | Example |
|----------|-------------|--------|---------|
| title | The title of the form. | any `string` | `Registration` |
| name | The API name of the form. Must be a camel-cased identifier used as a human readable identifier. | any `string` | `registration` |
| path | The URL path of the form. This is relative to the base URL of the Project API, and it can contain nested paths such as "user/login". | any `string` | For the following form @ https://examples.form.io/user/login, the base URL of this project is "https://examples.form.io" and the **path** is ```user/login``` |
| type | This is the type of form that is defined. Currently, there are just two types, ```resource``` and ```form```. Resources are special kinds of forms that serve as data structures that can be pulled into other forms through the resource component | `form` or `resource` | `form` |
| display | The display configuration for this form, where each display interprets the JSON schema differently. For example, the `wizard` display turns any root `Panel` component into a separate page within a wizard workflow. | `form`, `wizard`, `pdf` | `form` |
| components | An array of form components where each component is defined through a separate Schema definition described in the Components Schema section. | Array of JSON components | <pre>[
  {
    "type": "textfield",
    "label": "First Name",
    "key": "firstName",
    "input": true
  },
  {
    "type": "textfield",
    "label": "Last Name",
    "key": "lastName",
    "input": true
  }
]</pre> |

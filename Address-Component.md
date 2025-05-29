The address form component is a special component that does lookups for addresses entered. It can be entered in free form and will save the address as well as geolocation and other information.

## JSON Schema
The JSON Schema definition for this component is defined as follows.

For the updated JSON Schema for this component, refer to the appropriate section in the [Form.io User Guide](https://help.form.io/userguide/form-building/form-components/advanced-components#tab-json-4).

### Core Properties
This component uses the core properties defined within the [Common Parameters](https://github.com/formio/formio.js/wiki/Components-JSON-Schema#common-parameters) section.

### Specific Properties

| Property | Description | Value | Required | Default |
|----------|-------------|-------|----------|---------|
| map | A description of the map settings for configuring the Google Maps API | <ul><li><strong>map.region</strong> - The region configuration for the map.</li><li><strong>map.key</strong> - The API key for the Google Maps integration.</li></ul> | false | {} |

The Form.io renderer allows for the creation of Custom components. These can be created by extending the base components within Form.io and then registering them within the core renderer. 

For a complete example on how to create your own library of Custom Components, please refer to the [Contrib Components](https://github.com/formio/contrib) repository.

A custom component looks like the following.

### Creating Custom Component
```js
/**
 * This file shows how to create a custom component.
 *
 * Get the base component class by referencing Formio.Components.components map.
 */
import { Components } from 'formiojs';
const FieldComponent = (Components as any).components.field;
import editForm from './CheckMatrix.form';

/**
 * Here we will derive from the base component which all Form.io form components derive from.
 *
 * @param component
 * @param options
 * @param data
 * @constructor
 */
export default class CheckMatrix extends (FieldComponent as any) {
  public checks: Array<Array<any>>;
  constructor(component, options, data) {
    super(component, options, data);
    this.checks = [];
  }

  static schema() {
    return FieldComponent.schema({
      type: 'checkmatrix',
      numRows: 3,
      numCols: 3
    });
  }

  public static editForm = editForm;

  static builderInfo = {
    title: 'Check Matrix',
    group: 'basic',
    icon: 'fa fa-table',
    weight: 70,
    documentation: 'http://help.form.io/userguide/#table',
    schema: CheckMatrix.schema()
  }

  get tableClass() {
    let tableClass = 'table ';
    ['striped', 'bordered', 'hover', 'condensed'].forEach((prop) => {
      if (this.component[prop]) {
        tableClass += `table-${prop} `;
      }
    });
    return tableClass;
  }

  renderCell(row, col) {
    return this.renderTemplate('input', {
      input: {
        type: 'input',
        ref: `${this.component.key}-${row}`,
        attr: {
          id: `${this.component.key}-${row}-${col}`,
          class: 'form-control',
          type: 'checkbox',
        }
      }
    });
  }

  public render(children) {
    return super.render(this.renderTemplate('checkmatrix', {
      tableClass: this.tableClass,
      renderCell: this.renderCell.bind(this)
    }));
  }

  /**
   * After the html string has been mounted into the dom, the dom element is returned here. Use refs to find specific
   * elements to attach functionality to.
   *
   * @param element
   * @returns {Promise}
   */
  attach(element) {
    const refs = {};

    for (let i = 0; i < this.component.numRows; i++) {
      refs[`${this.component.key}-${i}`] = 'multiple';
    }

    this.loadRefs(element, refs);

    this.checks = [];
    for (let i = 0; i < this.component.numRows; i++) {
      this.checks[i] = Array.prototype.slice.call(this.refs[`${this.component.key}-${i}`], 0);

      // Attach click events to each input in the row
      this.checks[i].forEach(input => {
        this.addEventListener(input, 'click', () => this.updateValue())
      });
    }

    // Allow basic component functionality to attach like field logic and tooltips.
    return super.attach(element);
  }

  /**
   * Get the value of the component from the dom elements.
   *
   * @returns {Array}
   */
  getValue() {
    var value = [];
    for (var rowIndex in this.checks) {
      var row = this.checks[rowIndex];
      value[rowIndex] = [];
      for (var colIndex in row) {
        var col = row[colIndex];
        value[rowIndex][colIndex] = !!col.checked;
      }
    }
    return value;
  }

  /**
   * Set the value of the component into the dom elements.
   *
   * @param value
   * @returns {boolean}
   */
  setValue(value) {
    if (!value) {
      return;
    }
    for (var rowIndex in this.checks) {
      var row = this.checks[rowIndex];
      if (!value[rowIndex]) {
        break;
      }
      for (var colIndex in row) {
        var col = row[colIndex];
        if (!value[rowIndex][colIndex]) {
          return false;
        }
        let checked = value[rowIndex][colIndex] ? 1 : 0;
        col.value = checked;
        col.checked = checked;
      }
    }
  }
}
```

This refers to a new template called "checkmatrix" which must be defined within the Module templates. A template looks like the following.

```html
<table class="{{ ctx.tableClass }}">
    <tbody>
        {% for (let i = 0; i < ctx.component.numRows; i++) { %}
            <tr>
                {% for (let j = 0; j < ctx.component.numCols; j++) { %}
                    <td>{{ ctx.renderCell(i, j) }}</td>
                {% } %}
            </tr>
        {% } %}
    </tbody>
</table>
```

### Custom Edit Forms
The **Edit Form** is the form that you see when you drag-and-drop a component onto the Form, and the modal shows up with a form where you can configure the form. This edit form can be fully customized by providing a Form.io JSON form within the return of the ```editForm``` method as follows.

```js
export default class CheckMatrix extends Base {
  static editForm() {
    return {
      components: [
        {
          type: 'textfield',
          key: 'label',
          label: 'Label'
        }
      ]
    };
  }
}
```

### Including components through Modules.
Components can be registered into the renderer the Form.io module system.  A module that defines a Custom Component looks like the following.

```js
{
  components: {
    checkmatrix: CheckMatrix
  },
  templates: {
    bootstrap: {
      checkmatrix: {
        form: /*** Template Function created using Lodash Templates (EJS compiled template) **/function() { return ''; }
      }
    }
  }
}
```

### Registering with a Module
Components can also be registered through the Module system. This is done as follows.

***MyModule.js***
```js
import CheckMatrix from './CheckMatrix';
import ButtonSelect from './ButtonSelect';
export default {
  components: {
    checkmatrix: CheckMatrix,
    buttonselect: ButtonSelect
  },
  templates: {
    bootstrap: {
      checkmatrix: `<div>..TEMPLATE FOR CHECKMATRIX...</div>`,
      buttonselect: `<div>....TEMPLATE FOR BUTTONSELECT...</div>`
    },
    bootstrap3: {
      checkmatrix: `<div>..TEMPLATE FOR CHECKMATRIX...</div>`,
      buttonselect: `<div>....TEMPLATE FOR BUTTONSELECT...</div>`
    }
  }
};
```

```js
import MyModule from './MyModule';
import { Formio } from 'formiojs';
Formio.use(MyModule);
```

For a complete example, go to the [Contrib Components](https://github.com/formio/contrib) repository.
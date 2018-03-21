Phraseapp is an external technology that allows users create and export a translation file that can be included in a Form.io application to accommodate different languages.  While form.io translations can be handled manually as showcases [here](https://github.com/formio/formio.js/wiki/Translations), Phraseapp provides a dashboard and interface that makes it very easy to edit and convert localization files online. 

## Form Construction
Creating a form that can interface with phrase app can be done either manually or by fetching any valid form definition.
```js
    Formio.createForm(document.getElementById('formio'), {
        "components": [{
          type: 'textfield',
          key: 'firstName',
          label: '[[__phrase_first_name_label__]]',
          placeholder: '[[__phrase_first_name_placeholder__]]',
          input: true
        }, {
          type: 'textfield',
          key: 'lastName',
          label: '[[__phrase_last_name_label__]]',
          placeholder: '[[__phrase_last_name_placeholder__]]',
          input: true
        }, {
          type: 'button',
          action: 'submit',
          label: '[[__phrase_submit__]]',
          theme: 'primary'
        }]
      });
    };
``` 


## Public Demo 
To sample this development experience, please view our [technical demo]('https://jsfiddle.net/Formio/brngocw5/embedded'). For any additional questions as it relates to Phraseapp, please refer to their [official documentation](https://phraseapp.com/docs/). Finally, for any Angular 2+ in-context example please reference our angular-formio [wiki page](https://github.com/formio/angular-formio/wiki/Phraseapp).
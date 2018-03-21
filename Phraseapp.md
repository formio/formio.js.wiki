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

Notice how several value properties are surrounded by [[__prase_<content>__]] notation. This ties into the Phraseapp config so the module can identify which items to edit.

```js
 window.PHRASEAPP_CONFIG = {
      projectId: '<YourProjectId>',
      prefix: '[[__',
      suffix: "__]]"
    };
```

Finally, create and define the phraseapp script that will pull and include the phraseapp in-context-editor like so:

```js
    (function() {
      var phraseapp = document.createElement('script');
      phraseapp.type = 'text/javascript';
      phraseapp.async = true;
      phraseapp.src = ['https://', 'phraseapp.com/assets/in-context-editor/2.0/app.js?', new Date().getTime()].join('');
      var s = document.getElementsByTagName('script')[0];
      s.parentNode.insertBefore(phraseapp, s);
    })();
```

## Public Demo 
To sample this development experience, please view our [technical demo]('https://jsfiddle.net/Formio/brngocw5/embedded'). For any additional questions as it relates to Phraseapp, please refer to their [official documentation](https://phraseapp.com/docs/). Finally, for any Angular 2+ in-context example please reference our angular-formio [wiki page](https://github.com/formio/angular-formio/wiki/Phraseapp).
The JavaScript API is a minimalistic API library that allows you to work with the Form.io API's within JavaScript.

### Usage
Creating an instance of Formio is simple, and takes only a path (URL String). The path can be different, depending on
the desired output. The Formio instance can also access higher level operations, depending on how granular of a path
you start with.

```javascript
var formio = new Formio(<path>);
```

## API

`formio.loadProject()` - Loads the parent Project.
  - Available to any valid Form.io resource URL.

`formio.saveProject()` - Saves the parent Project, using the given payload.
  - Available to any valid Form.io resource URL.

`formio.deleteProject()` - Deletes the parent Project.
  - Available to any valid Form.io resource URL.

`formio.loadForms()` - Loads all of the Forms.
  - Available to any valid Form.ui resource URL.

`formio.loadForm()` - Loads the given Form.
  - Requires the initial path to be a specific Form URL.

`formio.saveForm()` - Saves the given Form, using the given payload.
  - Requires the initial path to be a specific Form URL.

`formio.deleteForm()` - Deletes the given Form.
  - Requires the initial path to be a specific Form URL.

`formio.loadAction()` - Loads the given Action.
  - Requires the initial path to be a specific Action URL.

`formio.saveAction()` - Saves the given Action.
  - Requires the initial path to be a specific Action URL.

`formio.deleteAction()` - Deletes the given Action.
  - Requires the initial path to be a specific Action URL.

`formio.loadActions()` - Loads all of the Actions for a given Form.
  - Requires the initial path to be a specific Form URL.

`formio.availableActions()` - Loads all the Actions available for a given Form.
  - Requires the initial path to be a specific Form URL.

`formio.availableInfo()` - Loads all the settings available for a given Action.
  - Requires the initial path to be a specific Form URL.

`formio.loadSubmissions()` - Loads all of the Submissions for a given Form.
  - Requires the initial path to be a specific Form URL.

`formio.loadSubmission()` - Loads the given Submission.
  - Requires the initial path to be a specific Submission URL.

`formio.saveSubmission()` - Saves the given Submission, using the given payload.
  - Requires the initial path to be a specific Submission URL.

`formio.deleteSubmission()` - Deletes the given Submission.
  - Requires the initial path to be a specific Submission URL.

## Examples

### Loading a Project
```javascript
var formio = new Formio('https://myproject.form.io');
formio.loadProject().then(function(project) {
  console.log(project);

  // Load all the forms.
  formio.loadForms().then(function(forms) {
    console.log(forms);
  });
});
```

### Loading a Form
```javascript
var a = new Formio('myproject.form.io/myform');
var myForm = a.loadForm();

// Since we started with a specific Form, we can now access its Project.
var myProject = a.loadProject();
```

### Loading a Submission
```javascript
var a = new Formio('myproject.form.io/myform/submission/5736076036db24c3c679e778');
var mySubmission = a.loadSubmission();

// Since we started with a specific Submission, we can now access its Form and Project.
var myForm = a.loadForm();
var myProject = a.loadProject();
```

### Attach to HTML Form
This **Formio** library can also be used to attach an existing HTML Form to the Form.io API service using the ```Formio.form``` method. 
Let's suppose you have the following HTML form.

```
<form action='https://examples.form.io/example' id="myform">
  <label>First Name
  <input id="first-name" name="data[user][firstName]" type="text" placeholder="First name only" required="" autofocus="">
  <label>Last Name
  <input id="last-name" name="data[user][lastName]" type="text" placeholder="Last name only" required="" autofocus="">
  <label>Email
  <input id="email" name="data[user][email]" type="email" placeholder="example@domain.com" required="">
</form>
```

You can now attach this form to the Form.io API by calling the following.

```
var form = document.querySelector('form#myform');
Formio.form(form, function(err, submission) {
  console.log(submission);
});
```

This will now let the user fill out the form, and then when they press the submit button, will execute the API call into Form.io.

This also works with **jQuery** like so...

```
Formio.form($('form#myform'), function(err, submission) {
  console.log(submission);
});
```

### Providing success and danger alerts.
When using this library, you will need to provide the alerts and business logic once the submission is made. Using the form provided above,
you could create a simple alert system using the following logic below the form declaration.

```
<script type="text/javascript">
  var form = document.querySelector('form#myform');
  Formio.form(form, function(err) {
    var alert = document.createElement('div');
    if (err) {
      alert.setAttribute('class', 'formio-alert formio-danger');
      alert.appendChild(document.createTextNode(err));
    }
    else {
      alert.setAttribute('class', 'formio-alert formio-success');
      alert.appendChild(document.createTextNode('Submission Created'));
    }
    form.parentNode.insertBefore(alert, form);
  });
</script>
```

### Why is this different than a direct HTML form submit?
You can submit a form to Form.io with HTML directly using our API endpoint as the action, but those submissions will be made
anonymously. This code provides the authentication tokens which will allow you to do so using the authentication of the currently logged in user.

In addition, this library also provides plugin support to the submissions being made so that libraries like our Offline Mode can be utilized. 

## Plugin API

Formio.js can register plugins that can hook into request calls in several ways.

### Plugin methods

#### Formio.registerPlugin(plugin, [name])

Registers a plugin with Formio.js. An optional name parameter can be provided to be used with Formio.getPlugin().

A plugin must be an object, and can have any of the following optional properties:

 - `priority`: The priority of the plugin relative to other plugins that determines call order. Higher numbers have higher priority. If not specified it will default to a priority of 0.
 - `init`: An initialization function called when registered with Formio. It will receive the global Formio object as its first parameter.
 - `deregister`: A deregistration function called when deregistering with Formio. It will receive the global Formio object as its first parameter.

See [below](#plugin-hooks) on using hooks in your plugin.

#### Formio.getPlugin(name)

Returns the plugin registered with the given name.

#### Formio.deregisterPlugin(plugin)

Deregisters a plugin with Formio.js. It will call the `deregister` function on the plugin before deregistering. The `plugin` argument can be the instance of the plugin or the optional name given when registered. Returns true if the plugin was successfully deregistered, false if the plugin does not exist.

#### Formio.events

This is an [EventEmitter](https://nodejs.org/api/events.html) that you may use as an event publish/subscribe system in your plugins.

### Plugin hooks

Plugins can provide hooks that are invoked at different points in the library. To use a particular hook below, add a function to your plugin with the same name as the hook.

The following are the currently available hooks.

#### preRequest(requestArgs)

Called before a request. If you return a promise, Formio.js will wait for it to resolve before starting the request.

`requestArgs` is an object that contains the following properties:

 - `formio`: The Formio instance calling the request.
 - `type`: The type of resource being requested (ex: form, forms, submission).
 - `url`: The url being requested.
 - `method`: The HTTP request method.
 - `data`: The HTTP request body, if any.
 - `opts`: Any opts given to the request

#### request(requestArgs)

Called before a request, and gives plugins a chance fulfill the request before it is sent. If you return a non-null, non-undefined value (or a promise that resolves to one), that will be used as the results of the request instead of making the default network request.

Only the first highest priority that returns a value will replace the contents. Your plugin's hook will not be called if a higher priority plugin returns a value.

`requestArgs` is an object that contains the following properties:

 - `formio`: The Formio instance calling the request.
 - `type`: The type of resource being requested (ex: form, forms, submission).
 - `url`: The url being requested.
 - `method`: The HTTP request method.
 - `data`: The HTTP request body, if any.
 - `opts`: Any opts given to the request

#### wrapRequestPromise(promise, requestArgs)

Called when a request is made and gives plugins access to the promise that is returned when a user makes a request. The promise that is returned from this hook will be returned to the user. You may wrap the original promise or extend the promise chain with this hook. (You must return a promise that uses the original promise, or the promise returned to users will not resolve as expected).

`promise` is the promise of the request.

`requestArgs` is an object that contains the following properties:

 - `formio`: The Formio instance calling the request.
 - `type`: The type of resource being requested (ex: form, forms, submission).
 - `url`: The url being requested.
 - `method`: The HTTP request method.
 - `data`: The HTTP request body, if any.
 - `opts`: Any opts given to the request

#### preStaticRequest(requestArgs)

Same as `preRequest` hook but used for requests that use the global Formio object instead of a Formio instance. This includes functions like `Formio.loadProjects()`, `Formio.availableActions()`, `Formio.currentUser()`.

`requestArgs` is an object that contains the following properties:

 - `url`: The url being requested.
 - `method`: The HTTP request method.
 - `data`: The HTTP request body, if any.

#### staticRequest(requestArgs)

Same as `request` hook but used for requests that use the global Formio object instead of a Formio instance. This includes functions like `Formio.loadProjects()`, `Formio.availableActions()`, `Formio.currentUser()`.

`requestArgs` is an object that contains the following properties:

 - `url`: The url being requested.
 - `method`: The HTTP request method.
 - `data`: The HTTP request body, if any.

#### wrapStaticRequestPromise(promise, requestArgs)

Same as `wrapRequestPromise` hook but used for requests that use the global Formio object instead of a Formio instance. This includes functions like `Formio.loadProjects()`, `Formio.availableActions()`, `Formio.currentUser()`.

`promise` is the promise of the request.

`requestArgs` is an object that contains the following properties:

 - `url`: The url being requested.
 - `method`: The HTTP request method.
 - `data`: The HTTP request body, if any.

### Example Plugin

This example plugin will delay all requests by 5 seconds

```javascript
var DelayPlugin = {
  priority: 0,
  preRequest: function(requestArgs) {
    return new Promise(function(resolve, reject){
      setTimeout(resolve, 5000);
    })
  }
}

Formio.registerPlugin(DelayPlugin, 'delay');
// Can later access with
// Formio.getPlugin('delay')
```

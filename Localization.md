Create a _translate.json_ file in frontend/assets/locales/en/ with the translation key-value pairs:

```json
{
  "contact": {
    "firstName": "First Name",
    "lastName":"Last name",
    "birthday": "Birthday"
  },
  "action": {
    "submit": "Submit"
  }
}
```
Add the following attribute to your backend configuration file:
```javascript
resources: {
    i18n: "frontend/assets/locales"
  }
```
In your App controller, load your resource to make it available for the other components:

```javascript
this.loadResource('en');
```
By default it will load the _translate.json_ resource. You may specify a different resource though. 
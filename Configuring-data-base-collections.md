The websemble backend supports __NeDB__ collections. The following is a minimal configuration for a collection called _contacts_:

```javascript
// backend/config.js

module.exports = {
  persistence: {
    catalog: [
      {
        collectionName: "contacts",
        schema: "contacts/schema.json"
      }
    ]
  }
};
```
The schema.json file would be located in backend/persistence/catalogue/contacts folder, which should follow the [JSON Schema specification](http://json-schema.org/).

Supported attributes for the configuration include [NeDB options object](https://github.com/louischatriot/nedb#creatingloading-a-database). 
It is possible to trigger a refresh or rendering of a UI component in two ways. One is to dispatch a _render_ event in the UI component.

```javascript
// In the view controller
var myComponent = view.querySelector('my-component');
var renderEvent = new Event('render');
myComponent.dispatchEvent(renderEvent);
```

The other is to dispatch a _refresh_ event in the view. This will broadcast a _render_ event to all the UI components belonging to the view. 

```javascript
// In the view controller
this.refresh();
```
Which is the same as:

```javascript
// In the view controller
var refreshEvent = new Event('refresh');
view.dispatchEvent(refreshEvent);
```

A view refresh could also be triggered from the Application component dispatching a refresh event as above.
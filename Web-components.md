[Web components](http://webcomponents.org/) is a set of HTML specifications that enables developers to create modular custom elements. In the front end of a _Websemble_ application, everything is a component. There are three types of components: the app, views and ui components. The app component is a container for views and is responsible for higher level front end logic. It also connects the front end to the back end. Views are analogous to web pages, holding all the visual and logical elements to perform a certain task. UI components may be controls or display elements that hold functional units in the view. All components have the following features in common:

* They are custom html elements, represented by an html tag.
* They share the html element's lifecycle, which consist of the states created, attached, attribute changed and detached.
* They follow an MVC structure, which means they all have a model, a view and a controller.

The differences between app, views and ui components are the following:

* There is only one instance of the app component in the application front end. The app element contains all other component types.
* Views hold a reference to the app element, while ui components hold a reference of the parent view.
* Usually ui components have a shadow DOM template, while views may not have one, and usually display their content in the light DOM.
* The app element is concerned with the general front end logic, the views represent task division in a single view and ui components hold the minimal functional logic and/or display unit.

From the above description, it is clear that the front end components exhibit a hierarchical structure like the following:

```
app
 |
 +--> View
 |     |
 |     +--> ui component
 |     |
 |     +--> ui component
 |
 +--> View
```
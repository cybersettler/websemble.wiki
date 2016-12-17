Being based on [_Electron_](http://electron.atom.io/), _Websemble_ follows it's general structure, i.e., it has a backend that consists of a _Nodejs_ server, and a front end, which is a [_Chromium_](https://www.chromium.org/Home) window. The entry point of the application is in the backend, the front end is composed of web components that are divided in three groups: the application, views and ui components.

```[code]
/ Electron app
    |
    + Back end (Nodejs)
    |    + Entry point (App.js)
    |
    + Front end (Chromium)
         + App component (core-app)
             + views
                 + widgets (ui components)
```
The diagram above does not reflect a folder structure, instead it is representing a hierarchical analysis of the components. 
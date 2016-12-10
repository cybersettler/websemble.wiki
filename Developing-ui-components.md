There are two ways to include ui components in your project. Either they are part of the main project source or they are fetched as a dependency from a remote repository. In any case, the folder structure is basically the same, as shown below:

```
component
  |
  +- ui
      |
      +- Button
            |
            +- controller.js
            |
            +- view.html
```

The difference between having a component as a dependency and having it as part of the project main source is the place where the component folder is located. If the component is a dependency, then the component folder would be located at the root of the component project repository, otherwise, if it's part of the main application, then it would be located inside src/main folder.

## Component as dependency

Let's focus now on a component defined as a dependency taking the uiButton as an example, you can take a look at the source code here: [uiButton at Github](https://github.com/cybersettler/uiButton). The file structure of this project is as follows:

```
/
+- component
|      +- ui
|          +- Button
|            +- controller.js
|            +- view.html
|            +- shadowStyle.less
+- npm
|   +- package.json
+- resources
|   +- less
|        +- mixins
|             +- buttons.less
+- README.md
+- bower.json
```

Going through the structure above, the component folder tells the application what kind of components we're shipping, there could be more than one component. In our case we have a ui component called Button, and inside the Button folder we have a controller a view and a style file. The style file won't end up in the built version of the app, it will be compiled or processed, no matter if it's css, sass or less, and the css code will end up in the view.html file. Take note that the name of the style file matches the name of the variable to be replaced in the view.html file. In our case the file is called shadowStyle and the html template is the following:

```
<template class="shadow">
    <style><%- shadowStyle %></style>
    <button class="btn" type="button">
        <content></content>
    </button>
</template>
```

The resources folder may contain additional styling data under a folder that matches the styling language you are using, in our example is _less_. Since currently the uiButton component only supports Bootstrap, the less folder contains a mixins folder with the buttons mixin file. This file will be used when compiling the shadowStyle less file.

The npm folder holds a package.json for npm dependencies that will be installed in the application at build time.

At the root we have a bower.json file with component metadata. In our Websemble application's bower.json file, we state the uiButton dependecy like so:

```[json]
// ...

"dependencies": {
    "uiButton": "cybersettler/uiButton"
  }

//...
```
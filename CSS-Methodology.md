The combination of CSS Modules and PostCSS is my option. Never writing maintainable code has been so easy.

### Directory structure
The idea here is to keep React components and their assets contained inside individual directories within components, these include CSS files. We are using css-modules, so these styles are not going to conflict with any CSS class allocated in global scope.

_static/stylesheets/_ is the directory where the global styles of the app are present. Those styles that can apply to the whole application and are agnostic of any components.

### PostCSS
PostCSS is a tool (processor) for transforming styles with JS plugins. These plugins can lint your CSS, support variables and mixins, transpile future CSS syntax, inline images, and more.

### Css-modules
With CSS Modules, all class names are locally scoped by default. This means no more bugs from classname clashes. Its like free BEM and works great with postCSS.

### PostCSS plugins used: 
1. autoprefixer: automatic vendor prefixes. Vendor prefixes are automatically added (and removed if deprecated/useless depending on your browser scope) using autoprefixer).
2. Postcss-cssnext: Is a PostCSS plugin that helps you to use the latest CSS syntax today. It transforms new CSS specs into more compatible CSS so you don't need to wait for browser support. Through postcss-cssnext I got support for the rest of the gaps left by missing Sass features, for example:
variables
    1. Nested classes
    2. Mixins, Color functions
    3. Postcss-import: To get Sass-style @imports I used the postcss-import plugin. It helps on how organize the files using the inlining of @imports.
    4. cssnano for code optimization. 

### Bootstrap
I am loading Bootstrap styles and scripts in the Webpack2 bundle. Configuration file is _.bootstraprc_ file and it allows us to exactly define which parts of bootstrap to include. For example, if you are only using forms and buttons, you may leave unrelated features out of the bundle and only include those. Bundle size is reduced considerably this way. See bootstrap-loader at _https://github.com/shakacode/bootstrap-loader_

### Stylelint
stylelint css catches bugs and helps keep you and your team on consistent with the standards and conventions you define.


## jade

```
ppc
|
├── jade
|   |
|   ├── index.jade
|   ├── home.jade
|   ├── about.jade
|   |
|   ├── base
|   |   |
|   |   ├── layout.jade
|   |   ├── header.jade
|   |   ├── footer.jade
|   |   └── popups.jade
|   |   
|   └── views
|       |
|       ├── home.jade
|       └── about.jade
|
```
## styl

```
ppc
|
├── styl
|    ├── app
|    |   |
|    |   ├── app.styl
|    |   |
|    |   ├── base
|    |   |   |
|    |   |   ├── layout
|    |   |   |   ├── layout.styl
|    |   |   |   └── requires
|    |   |   |       └── layout.media.styl
|    |   |   └── popups
|    |   |       ├── popups.styl
|    |   |       └── requires
|    |   |           └── popups.media.styl
|    |   |   
|    |   └── views
|    |       |
|    |       ├── home
|    |       |   ├── home.styl
|    |       |   └── requires
|    |       |       └── home.media.styl
|    |       └── about
|    |           ├── about.styl
|    |           └── requires
|    |               └── about.media.styl
|    |   
|    └── libs
|
|
```
## coffee

```
ppc
|
├── coffee
|    ├── app
|    |   |
|    |   ├── app.coffee
|    |   ├── app.config.coffee
|    |   ├── app.commons.coffee
|    |   ├── app.controllers.coffee
|    |   ├── app.directives.coffee
|    |   ├── app.services.coffee
|    |   |
|    |   ├── base
|    |   |   |
|    |   |   ├── layout
|    |   |   |   ├── layout.controllers.coffee
|    |   |   |   └── layout.directives.coffee
|    |   |   |  
|    |   |   └── popups
|    |   |       ├── popups.controllers.coffee
|    |   |       └── popups.directives.coffee
|    |   |   
|    |   ├── components
|    |   |   |
|    |   |   ├── timer
|    |   |   |   ├── index.jade
|    |   |   |   ├── index.styl
|    |   |   |   ├── controller.coffee
|    |   |   |   ├── directive.coffee
|    |   |   |   └── service.coffee
|    |   |   |
|    |   |   └── captha
|    |   |      ├── index.jade
|    |   |      ├── index.styl
|    |   |      ├── controller.coffee
|    |   |      ├── directive.coffee
|    |   |      └── service.coffee
|    |   |   
|    |   └── views
|    |       |
|    |       ├── home
|    |       |   ├── home.controllers.coffee
|    |       |   └── home.directives.coffee
|    |       |  
|    |       └── about
|    |           ├── about.controllers.coffee
|    |           └── about.directives.coffee
|    |   
|    └── libs
|
```
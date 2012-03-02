Slider.js (http://sliderjs.org) is a web image slideshow engine built with latest web technologies. 
It is written in Javascript and relies on CSS Transitions, HTML5 Canvas and GLSL Shaders (WebGL) to perform different kind of image transitions.

## Functional scalability

Slider.js aims to be as customizable and extensible as possible in many ways.

* It's based on a scalable core architecture: Every part of the Slider is define in a module. Each module access to others through a sandbox which give loose coupling.
* You can pick and load only the modules you want.
* You can easily create your own module.
* It uses a [mixable template system based on CSS selector](http://blog.greweb.fr/2012/02/css-selector-based-templating-example-with-javascript/).
* You can easily add your own transitions.

## API

Slider.js creates a sliderjs namespace in window.

`sliderjs.Slider` is the constructor for creating a new slider. It takes a DOM element container and an options object containing every options to init the Slider with:

### Instanciation

```
var options = { ... }
var container = document.getElementById("mySuperSlider")
var slider = new sliderjs.Slider(container, options)
```

**All of the following methods are chainable** (except for getters).

### Get an option
```
vae value = slider.opt('optname')
```

### Set an option
```
slider.opt('optname', myNewValue)
```

### .optname() shortcut
You can also use the generated method for option.

For instance with the slides option:
```
var slides = slider.slides()
```

and
```
slider.slides(myNewSlides)
```

It's a less safe but more estetic way of using `.opt`.


### Events

### List modules

```
slider.modules.list()
```

### Stop/Start a module

```
slider.modules.stop("modulename")
slider.modules.start("modulename")
```


# A module

Every Slider option is related to a module having the same name. The value you give to an option is handle by this module.
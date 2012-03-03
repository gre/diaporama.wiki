Slider.js (http://sliderjs.org) is a web image slideshow engine built with latest web technologies. 
It is written in Javascript and relies on CSS Transitions, HTML5 Canvas and GLSL Shaders (WebGL) to perform different kind of image transitions.

## Functional scalability

Slider.js aims to be as customizable and extensible as possible in many ways.

* It's based on a scalable core architecture: Every part of the Slider is define in a module. Each module access to others through a sandbox which give loose coupling.
* You can easily create your own modules, transitions, themes, ...
* You can pick and load only the modules, transitions, themes you want.
* It uses a [mixable template system based on CSS selector](http://blog.greweb.fr/2012/02/css-selector-based-templating-example-with-javascript/).
* Modules are configurable with options.

# API

Slider.js creates a sliderjs namespace in window.

### Basic usage

`sliderjs.Slider` is the constructor for creating a new slider. It takes a DOM element container and an options object containing every options to init the Slider with:

```
var slider = new sliderjs.Slider(document.getElementById("mySuperSlider"), { opt1: 123, opt2: "foo" })
```

To know what options to give, please refer to modules. In fact, each option is handle by a module having the same name. See the related module to know what value it can take.

**All of the following methods are chainable** (except for getters).

### Get an option
```
var value = slider.opt('optname')
```

### Set an option
```
slider.opt('optname', myNewValue)
```

### Generate option methods
You can also use the generated method for option.

For instance with the _slides_ option:
```
var slides = slider.slides()
```

and
```
slider.slides(myNewSlides)
```

It's a less safe but more esthetic way of using `.opt`.

## Events

Slider.js has a buit in event system. Some events are automatically triggered. For instance every time an option is changed, a `optname+"Changed"` event is triggered.

### Bind/Unbind an event
```
slider.on("eventname", callback); // see also .once()
slider.off("eventname", callback);
```
### Trigger an event
```
slider.trigger("eventname", callback);
```

## Modules

The `modules` slider option can be gived in the constructor to load specific modules. By default, every available modules are loaded.
You can also use `exceptModules` to exclude some modules.

```
var option = { exceptModules: "pages, loopBar, nextControl" }
```

### List started modules

```
slider.modules.list()
```

### Stop/Start a module

```
slider.modules.stop("modulename")
slider.modules.start("modulename")
```

# Deep into a Slider.js module

Every Slider option is related to a module having the same name. The value you give to an option is handle by this module.

Basically a module is an atomic feature added in the Slider.

...

# Themes

# Transitions

## CSS

## Canvas

## GLSL Shaders

# Unit Testing

# About jQuery and other libraries
...
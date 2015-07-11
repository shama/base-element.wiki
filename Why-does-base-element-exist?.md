This page outlines the architecture goals of `base-element` and why it exists.

## Problem

Most DOM rendering tools/libraries/frameworks all require the end user to use their framework in order to render elements created using their framework.

While convenient, this gets very problematic for the maintainer of all those elements. Each time the framework or DOM rendering library is updated, all of your elements also need to be updated in order to continue running together.

For example, we used `FrameWorkX@1.0.0` to create a bunch of elements. Each of those elements require `FrameWorkX` to render:

```js
var FrameWorkX = require('frameworkx')
var Fieldset = require('x-fieldset')
var MyButton = require('x-my-button')
var MyInput = require('x-my-input')

var elements = Fieldset([MyInput('Enter your name'), MyButton('Submit')])
FrameWorkX.render(elements, document.body)
```

Some time later `FrameWorkX@1.1.0` is released with some API changes that requires you to update your elements.

Luckily you had some free time and were able to easily upgrade `x-my-button` and `x-my-input`. Unfortunately the maintainer of `x-fieldset` has not.

Because `x-fieldset` requires `FrameWorkX@1.0.0`, you are forced to stay on `FrameWorkX@1.0.0` and old compatible versions of all your elements until it gets updated.

Leaving you stuck on old versions or forced to rewrite a lot of code.

## Solution

Create elements that run standalone.

If each element can render itself independently, then a framework or rendering library is not required of the end user.

Every element created with `base-element` can run standalone. So over time as you create elements and `base-element` gets updated, you can iteratively choose to upgrade. Old elements will run in tandem with new elements. No upgrades are forced.

By not breaking existing elements, we create a much more stable element ecosystem.
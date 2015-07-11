## Problem

Most DOM rendering tools/libraries/frameworks all require the end user to use their framework in order to render elements created using their framework.

While convenient, this gets very problematic for the maintainer of all those elements. Each time the framework or DOM rendering library is updated, all of your elements also need to be updated in order to continue running together.

For example, we used `FrameWorkX@1.0.0` to create a bunch of elements. Each of those elements require `FrameWorkX` to render:

```js
var FrameWorkX = require('frameworkx')
var fieldset = require('x-fieldset')
var myButton = require('x-my-button')
var myInput = require('x-my-input')

var elements = fieldset.render([
  myInput.render('Enter your name'),
  myButton.render('Submit')
])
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

Here is the same example with elements created using `base-element`:

```js
var fieldset = require('x-fieldset')(document.body)
var mybutton = require('x-my-button')()
var myinput = require('x-my-input')()

fieldset.render([
  myinput.render('Enter your name'),
  mybutton.render('Submit')
])
```
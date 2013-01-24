Sometimes all you really need is a simple button to reformat a link or a form button. Especially when trying to perform rapid prototyping a simple button can slow you down.

## Call in a Button

By default to call a button to an element all you need to do is call the class ```button```, and your done. That's it. This default class performs all the work in padding, sizing, and shaping your element to look like a button. Generally buttons are only used on sites I have worked on in two places: links and forms. Though theoretically you can make anything a button, well, anyways I digress.

**Example**
```html
<a href="#" class="button small">Small Button</a>
```

## Colors

When you attach the ```button``` class you will get a black button. It was better than using grey, since those look like deactivated buttons anyways. However, buttons come in 7 flavors.

* Black ```black```
* Blue ```blue```
* Green ```green```
* Grey ```grey```
* Red ```red```
* Yellow ```yellow```

``` html
<a href="#" class="button red">I'm a Button</a>
```

## Sizes

Colors are not the only feature that you have a your disposal. If the button by default is too large for you tastes you can shrink it with the addition of the class ```small```.

``` html
<a href="#" class="button small red">I'm a Tiny Button</a>
```

Though if you by chance need a larger button for your page for a possibly "buy" button then you can make it larger by adding the class ```large```.

``` html
<a href="#" class="button large blue">I'm a Large Button</a>
```

Give the buttons a whirl.
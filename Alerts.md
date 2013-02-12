Need to display an alert to a user, or warn them about impending work that will be taking place on your site. No matter the option that can help. The default alert box doesn't do much of anything except display information in a grey box.

```html
<div class="alert">
	<span href="#" class="close"></span>
	<p>This is default alert box!</p>
</div>
```

However, you might have to alert a user in clear definable ways such as give them an error message, information, warn them of some changes, or tell them that their work has been saved. All these options exist and require only a class change.

**Error Message**
```html
<div class="alert error">
	...
</div>
```

**Warning Message**
```html
<div class="alert warning">
	...
</div>
```

**Informative Message**
```html
<div class="alert info">
	...
</div>
```

**Success Message**
```html
<div class="alert success">
	...
</div>
```
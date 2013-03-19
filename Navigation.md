A site needs to move users from one page to another in their site structure. This is a basic feature of any site that can become troublesome when having to rebuild basic functionality over and over again. 

A basic HTML5 navigation structure might look like this:
```html
<nav>
	<ul>
		<li><a href="#">Home</a></li>
		<li><a href="#">Test 2</a></li>
		<li><a href="#">Test 3</a></li>
		<li><a href="#">Test 4</a></li>
	</ul>
</nav>
```

This code produces a basic horizontal navigation that can be used for main navigation or in page for jumping between subpages. Though there is one more flavor that includes stacked navigation. Stacked navigation is essentially vertical navigation where links are designed to flow down the length of a page rather than across it.

```html
<nav class="stacked">
	...
</nav>
```
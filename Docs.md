# Setup
Download the latest distribution files from the [repo](https://github.com/Aotik/Prowl)

Include the CSS files in the `head` of your page (`prowl.css` is required unless you know what you're doing):
```html
<link rel="stylesheet" href="../dist/prowl.css">
<link rel="stylesheet" href="../dist/prowl_theme.css">
```

Include the JS just before `</body>`
```html
<script src="../dist/prowl.js"></script>
```

Create the basic modal

```html
<a class="open">Open the modal</a>
<div class="prowl">
  <div class="prowl-overlay">
	<div class="prowl-modal">
		<h2>It's a modal!</h2>
		<div class="button toggle">
		    Close
		</div>
	</div>
  </div>
</div>
```

Initiate it based on what toggle you want to trigger the modal (we use the class `.open` from the html above)
```Javascript
$('.open').prowl()
```
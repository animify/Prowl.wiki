Assign the instance to a variable and take advantage of methods:

```Javascript
let inst = $('.open').prowl()
```

**open()**

Opens the modal

```Javascript
inst.open()
```

**close()**

Closes the modal

```Javascript
inst.close()
```

**getState()**

Gets the current state of the modal

```Javascript
inst.getState()
```

**toggle()**

Toggles the current visibility of the modal

```Javascript
inst.toggle()
```

**validColor(color)**

Pass a color and check if it is valid for the overlay background

```Javascript
inst.validColor("#000000")
```
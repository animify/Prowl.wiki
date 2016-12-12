Assign functions to inner events on state transitions

**onOpen**

Calls the passed function when the modal opens

```Javascript
let inst = $('.click').prowl({
	onOpen: () => {
		console.log('Modal has opened')
	}
})
```

**onClose**

Calls the passed function when the modal closes

```Javascript
let inst = $('.click').prowl({
	onClose: () => {
		console.log('Modal has closed')
	}
})
```

**onOpening**

Calls the passed function when the modal is opening (the time between the trigger to the time the animation finishes)

```Javascript
let inst = $('.click').prowl({
	onOpening: () => {
		console.log('Modal is opening')
	}
})
```


**onClosing**

Calls the passed function when the modal is closing (the time between the trigger to the time the animation finishes)

```Javascript
let inst = $('.click').prowl({
	onClosing: () => {
		console.log('Modal is closing')
	}
})
```
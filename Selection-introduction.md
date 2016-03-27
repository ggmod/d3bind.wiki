#Selection bindings

D3bind extends the d3.js selections in a way that enables you to bind observables to the view elements. 

```javascript
var model = d3bind.observable({ myValue: 'bar' });
d3bind.select('body').append('div').bindText(model.$myValue); // <div>bar</div>
model.myValue = 'foo';  // <div>foo</div>
```

The selection returned by ```d3bind.select``` is a simple d3.js selection with additional bind methods. The bind methods accept anything that implements the Observable interface (see [[Observables|Observables introduction]]) , for example the properties of observable objects, ObservableValue instances, the $length property of an ObservableArray.

## Bind functions

The bind functions available are the following:
```
.bindText(observable, [converter], [transition])
.bindHtml(observable, [converter])
.bindClassed(className, observable, [converter])
.bindStyle(styleName, observable, [converter], [transition])
.bindAttr(attrName, observable, [converter], [transition])
.bindProperty(propertyName, observable, [converter])
```

In each case, the parameter called observable can be anything that implements the Observable interface, or an array of objects implementing the Observable interface. 

The optional converter parameter is always a function, and its input is the current value of the observable (or current values, if the observable parameter is an array of observables).

The optional transition parameter is an object with a transition property, that specifies a function that can modify the d3.js transition object used when the bound model value changes. (This is admittedly not a very elegant part of the API, but it's a consequence of how transitions work in d3.js v3.)


## Converters
The bind methods usually accept a converter function as the second parameter.
```javascript
.bindText(modal.$myValue, value => value.toUpperCase()); // <div>FOO</div>
```
It's also possible to bind to multiple observables, and then the view element will be updated if any of them change. In this case it's always necessary to define a converter function:
```javascript
var model = d3bind.observable({ a: 2, b: 3 });
d3bind.select('body').append('div')
  .bindText([model.$a, model.$b], (a, b) => a + b); // <div>5</div>
```

## Transitions

It's possible to combine observable bindings with transitions. This way every time the model value changes, the view element will transition from the current state into the new one. The transition property of the last parameter is a function that lets you modify the transition object used when the model value changes.

```javascript
.bindAttr("x", model.$x, { transition: t => t.duration(750) })
// or combined with a converter:
.bindAttr("x", model.$x, x => x*10, { transition: t => t.duration(750) })
```

## Unbinding

If you remove a selection with the ```selection.remove()``` function, then the selection and all of its descendants in the DOM tree will automatically unsubscribe from all of their bindings. This way you don't have to worry about memory leaks, where the DOM elements removed from the document would still react to changes in the model. (This works even if you remove at the end of a transition with the ```transition.remove()``` function.)

But if you want to manually manage to subscribtions of the view elements, then you can use ```selection.remove(true)``` to remove the view elements without removing the bindings. And then later you can manually remove the bindings by calling ```selection.unbindAll()``` or just a single binding by calling for example ```selection.unbindText()```.

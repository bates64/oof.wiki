<h1 align='center'> 😤 oof docs </h1>

`oof.js` exports the following object.
```js
window.oof = {
  version: String,
  usingMorphdom: Boolean, // true if `window.morphdom` is present

  // convenience function for quickly extending El and instancing it
  mini(selector, renderFn, initialState) { ... },

  // classes - see below
  El, Changeable, Value, Reference, Computed, Dictionary
}
```

---

## El
The El class is the one you will be using the most. It is intended to be extended _by you_ in order to
create oof components. e.g.

```js
class MyComponent extends oof.El {
  init(opts) {
    // Declare initial state
    return []
  }

  // You MUST declare this method
  render(...state) {
    // Render to a new HTMLElement
    return document.createElement('article')
  }

  destroy() {
    // Cleanup any state or timers
  }
}
```

#### new El(_string_ selector, _object_ opts)
Mounts the element `El` to CSS selector `selector` and sets up state for it. Will call `El#init`
immediately to figure out initial state. Both arguments are optional.

* **selector** should be a CSS selector of where you want to mount your component. If you don't provide
  it, you will have to manually render your component. Keep in mind that this selector should be for
  the **parent** and the new element will be appended as a child to the parent.
* **opts** is an object of options that will be passed to the El's `init()` method. Use it for
  per-instance options.

#### El#init(_object_ opts) -> [ ...Changeable ]
This method should be overwritten by your component's extension. It should return an array of
[Changeables](#changeable), which will most likely be [Value](#values). This will be your
component's initial state, and the state's values will be passed to `El#render`.

#### El#render(..._Changeable_ changeables) -> HTMLElement
This method **must** be overwritten by your component's extension of the El class or it will throw an
error. It should return an HTMLElement based on the current state, which it is passed as arguments.

* **changeables** is the current value of every [Changeable](#changeable) declared in the `El#init` method.

#### El#destroy()
Should perform cleanup operations, like `clearInterval`s and stuff. You don't have to overwrite
this method - the default behaviour does nothing.

---

## Changeable
**extended by [Value](#value), [Reference](#reference), [Computed](#computed)**

Changeables are essentially observable types. They have a `value` and a set of `listeners`. You can
listen for changes to a Changeable by calling its `onChange(callback)` method. You can also directly
set its value by calling `set(newValue)`.

The best way to understand these are to look at [Values](#value).

#### static Changeable.valueOf(_any_ object)
If the given object is a Changeable, this gets its value. 
Otherwise, it just returns the object. This is handy when you're making
a function which is designed to take either an object or a Changeable.

#### new Changeable()
Creates a new Changeable with the initial value _undefined_. Changeables are pretty
useless on their own, so it is recommended you either extend it or use a superclass
of it instead, like [Value](#value) or [Reference](#reference).

#### Changeable#onChange(_function_ listener)
Will call `listener(newValue)` whenever `this.set` is called.

#### Changeable#set(_any_ newValue)
Sets the value of this Changeable to `newValue` and calls any `onChange` listeners with the new value.

---

## Value
**extends [Changeable](#changeable)**

Just a **Changeable** with an initial value. These are fairly simple and easy to understand
with a single example:

```js
const foo = new oof.Value(25)

foo.onChange(val => console.log('foo changed to', val))
foo.set(26)

// "foo changed to 26"
```

#### new Value(_any_ initialValue)
Creates a new observable Value with an initial value of `initialValue`.

#### inherits #set, #onChange

---

## Reference
**extends [Changeable](#changeable)**

A **Changeable** form of `parent[property]`. Will be `set` whenever `parent` or `property` change,
provided they are `Changeable`s. If either is undefined or null, it will be set to `null`.

References work very well with arrays.

```js
const foo = new oof.Changeable()
const ref = new oof.Reference({ foo }, 'foo') // like ({ foo })['foo']

ref.onChange(val => console.log('ref changed to', val))
foo.set("test")

// "ref changed to test"
```

#### new Reference(_any_ parent, _any_ property)
See description above. Equivalent to `parent[property]`, but Changeable.

#### Reference#update()
Forces an update to `this.value`.

#### inherits #set, #onChange

---

## Computed
**extends [Changeable](#changeable)**

A simple "computed" value. Computeds depend on other changeables;
when any of the computed's changeable dependencies change, it immediately updates
its value. This value is computed according to the given callback
function.

Computeds work with promises. If you want to make your callback an
async function, it'll work just fine; the computed's value won't be
updated until the promise resolves.

#### new Computed([ ..._Changeable_ dependencies ], _function_ fn)
The value of this computed will always be equal to `fn(...dependencyValues)`. If any of
the dependency Changeables emit `onChange`, `this.value` will be recomputed.

```js
const name = new oof.Value('Joshua')
const greeting = new oof.Value('Hello')
const message = new oof.Computed(
  [ name, greeting ],
  (name, greeting) => `${greeting}, ${name}!`
)

message.onChange(console.log)

greeting.set('Welcome') // logs "Welcome, Joshua"
name.set('Liam') // logs "Welcome, Liam"
```

#### Computed#update()
Forces an update to `this.value`.

#### inherits #set, #onChange

---

## Dictionary
Just like a normal object, except it emits `onPropertyChange` whenever a property
is set on it. Works via `Proxy`, so you can just pretend it's a normal object:

```js
const dict = new oof.Dictionary({ foo: 'bar' })

dict.onPropertyChange(console.log)
dict.foo = 'baz' // logs "baz"
```

#### new Dictionary(_object_ data)
Returns a `Proxy` around `data` that catches `set` events and emits `onPropertyChange`
whenever a property is set, created, or removed.

#### Dictionary#onPropertyChange(_function_ listener) -> { _function_ remove }
Like `Changeable#onChange` - will call `listener(key, newValue)` whenever a property is
changed on this object.

Call the returned `remove` function to redact the listener and no longer receive updates.
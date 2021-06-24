# Tank

Available from `v0.0.4-alpha.2^`

Content
---
[Starting out](#starting-out) \
[Adding items](#adding-items) \
[Getting items](#getting-items) \
[Looping through entire tank](#looping-through-entire-tank) \
[Deleting items](#deleting-items) \
[Logging tank](#logging-tank) \
[Pushing items](#pushing-items) \
[Popping the top](#popping-the-top) \
[Stamping values](#stamping-values) \
[Caching data](#caching-data) \
[Logging all cache](#logging-all-cache)

## Starting out

To get started with a tank, just use `shwijs#Tank` class!

```js

const shwijs = require("shwi-js");
const Tank = shwijs.Tank;

const myTank = new Tank("my tank");
// Creates a new tank!

```

## Adding items
 `Tank#set(key, value)`

To add items, use the `Tank#set()` method that takes in a key and a value for the tank.

```js

const { Tank } = require("shwi-js");

const myTank = new Tank();
myTank.set("your key here", "your value here");
// You can also use wobjects for the value, arrays, other classes, anything.
// This is NOT like stack.

```

## Getting items 
`Tank#get(key)`

Getting items is even easier! Just use the `Tank#get()` method that takes in a key.

```js
const { Tank } = require("shwi-js");
const myTank = new Tank();
myTank.set("date", new Date());
myTank.get("date");
//=> Gets the date
```

## Looping through entire tank 
`Tank#forEachOf(callback)`

You can loop through the entire tank using the `Tank#forEachOf()` method which takes in a callback function with a single parameter of the element value.

```js
const { Tank } = require("shwi-js");
const myTank = new Tank();
myTank.set("key1", "value1");
myTank.set("key2", "value2");
myTank.forEachOf(value => {
  console.log(value);
})
//=> value1, value2
```

## Deleting items 
`Tank#delete(key)`

To delete an item from the tank, use the `Tank#delete()` method that takes in the key of the item you want to delete.

```js
const { Tank } = require("shwi-js");
const myTank = new Tank();
myTank.set("key", "value");
//=> {key: "value"}
myTank.delete("key");
//=> {}
```

## Logging tank 
`Tank#log()`

You can also log all items in the tank using the `Tank#log()` method. \
Log output:

```
{
  "key": "value",
  "key2": "value2",
  ...
}
```
This logs it as JSON. \
If you want the *Object* in the tank, use `Tank#cell` object property.

## Pushing items 
`Tank#push(value)`

Push an item to the top for easy access from where you can get it back using the
`Tank#top` property.

## Popping the top 
`Tank#pop()`

Using the pop method, you can pop off the top of the tank and return it back if you want. (Just like a stack. Hmmm.)

## Stamping values 
`Tank#stamp(value)`

A new feature is the ability to stamp items to the tank. This returns a `Date` object (native javascript object) which you can use to get the item back. Useful for when you don't care about keys or want to keep track of time.

```js
const { Tank } = require("shwi-js");
const myTank = new Tank();
const timeOfStamping = myTank.stamp("never gonna give you up");
console.log(myTank.get(timeOfStamping.getTime()));
//=> "never gonna give you up"
```

## Caching data 
`Tank#cacheM(message, state?)`

You can also use the `Tank#cacheM()` method to cache states or messages or anything in the tank. The states used are `info|warning|error|success` Which all have different bright colors. Info = blue/cyan. Warning = yellow. Error = red. 
And, of course, Success = green. \
The color logging is done automatically when you create the cache.

```js
const { Tank } = require("shwi-js");
const myTank = new Tank("doc");

myTank.cacheM("Never gonna let you down", "error");
//=> (in bright red color) [app/tank/doc/error]:  (color resets) Never gonna let you down
```

## Logging all cache 
`Tank#logCache()`

Logs all the cache (in json format).

To get the native object, use `Tank#cache`.

## That's it for the tank for now!
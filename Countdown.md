# Countdown
`shwijs#Countdown(time_in_seconds, callback(err, elapsed, remaining))`

Available from `v0.0.5-alpha.1^`.

The countdown function allows you to count down for certain amount of seconds, calling your function every second!

```js

const shwijs = require("shwi-js");

shwijs.Countdown(5, (err, elapsed, remaining) => {

  if (err) return err;

  shwijs.Log(elapsed, remaining);

  shwijs.Log(`Counting down, Remaining time is ${remaining}`);
  
})
/** outputs:
[Node/shwi-js] 0 5
[Node/shwi-js] Counting down, Remaining time is 5
[Node/shwi-js] 1 4
[Node/shwi-js] Counting down, Remaining time is 4
[Node/shwi-js] 2 3
[Node/shwi-js] Counting down, Remaining time is 3
[Node/shwi-js] 3 2
[Node/shwi-js] Counting down, Remaining time is 2
[Node/shwi-js] 4 1
[Node/shwi-js] Counting down, Remaining time is 1
 */

```

If you want to do something after that certain time,

```js
const shwijs = require("shwi-js");

shwijs.Countdown(5, (err, elapsed, remaining) => {
  if (err) return err;
  shwijs.Log(`Doing something in ${remaining}!`);
},
() => {
  // Do your thing here
})
```

Currently, this is the way you have to do this. But, there will be an automated process for this in the future too :)

## That's it for Countdown!
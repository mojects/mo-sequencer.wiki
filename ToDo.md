# ToDo

## Overview of current implementation

Current implementation uses regexp to determine, where we have async function calls.
This is pretty _blind_ approach, because it do not recognises if instruction is inside of condition (which maybe never met), or loop, etc..

## "Smart parsing"

Therefore we need somehow parse js, for example like js interpreters do, using ability to understand which instruction does what and if/how many times/when we need to do async call.

Thoughts:
* https://github.com/NeilFraser/JS-Interpreter
* https://www.google.com.ua/webhp?sourceid=chrome-instant&ion=1&espv=2&es_th=1&ie=UTF-8#q=js%20interpreter&es_th=1
* http://esprima.org/
* https://www.google.com.ua/webhp?sourceid=chrome-instant&ion=1&espv=2&es_th=1&ie=UTF-8#q=parser+js

Above is a list of tools which may fit, though this is open question (maybe there is some other cool approach for getting to our goal).

## From what to start

The best first step seems to be - play with tools which may fit.
For example, make some draft code using interpreter or parsing library, which allows to:

Execute conditions:
```js
// (~˘▾˘)~ mo-sequencer: ~~ is call of async function; ~! is call of promise
sequencer((__o, __0) => { eval(__o)}, () => {
  if(false) ~~increment();
  assert.equal(~~increment(), 1);
});
// Note: assert - is assertion library for chai - one of approach for testing

var accumulator = 0;
function increment(callback) {
  setTimeout(function() {
    accumulator++;
    callback(null, accumulator);
  }, 1);
}
```

Declare sub-functions:
```js
// (~˘▾˘)~ mo-sequencer: ~~ is call of async function; ~! is call of promise
sequencer((__o, __0) => { eval(__o)}, () => {
  assert.equal(~~asyncMultiplier(1), 2);

  function asyncMultiplier(number, callback) {
    setTimeout(function() {
      callback(null, number * 2);
    }, 1);
  }
});
```

Declare variables:
```js
// (~˘▾˘)~ mo-sequencer: ~~ is call of async function; ~! is call of promise
sequencer((__o, __0) => { eval(__o)}, () => {
  var result;
  result = ~~asyncMultiplier(1);
  assert.equal(result, 2);
});

function asyncMultiplier(number, callback) {
  setTimeout(function() {
    callback(null, number * 2);
  }, 1);
}
```

If chosen library allows to implement it smooth ([just like a silk](https://www.youtube.com/watch?v=2J5xs2ukksE)) - then we can go on and use it for all further constructions.

With regards to code style - take a quick look at [[Contribution guide]]

## Other features

"Surprised eyes" construction looks a bit ugly and such option like babel sugar may be helpful.
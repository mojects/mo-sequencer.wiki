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

Above is list of tools which may fit, though this is open question (maybe there is some other cool approach for getting to our goal).

## Other features

"Surprised eyes" construction looks a bit ugly and such option like babel sugar may be helpful.
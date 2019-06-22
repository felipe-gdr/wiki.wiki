[Jake Archibald's talk about the Javascript event loop](https://www.youtube.com/watch?v=cCOL7MC4Pl0)

## Overview of the event loop
![Javascript event loop diagram](https://github.com/felipe-gdr/wiki/blob/master/images/javascript-event-loop/js-event-loop-diagram.png)

## Request animation frame

* Usually screens have a frame rate of 60 Frames Per Seconds (aka 60 hertz)

* Tasks that animate elements should run inside a `requestAnimationFrame`

![Animation with setTimeout 0](https://github.com/felipe-gdr/wiki/blob/master/images/javascript-event-loop/animate-with-settimeout-0.png)

![Animation with setTimeout 1000/60](https://github.com/felipe-gdr/wiki/blob/master/images/javascript-event-loop/animate-with-settimeout-1000-60.png)

![Animation with requestAnimationFrame](https://github.com/felipe-gdr/wiki/blob/master/images/javascript-event-loop/animate-with-raf.png)

## Microtasks

`Promise` uses microtasks. They are async, so they run after all syncronous code has run. Another way of putting it: they run when the Javascript stack is empty.


### Differences in how the 3 queues process items:

[Nice queue explanation in the presentation](https://youtu.be/cCOL7MC4Pl0?t=1656)

1. Tasks: process a single item and yield.
2. Animation callbacks: process all queued items and yield. Items queued during processing are processed on the next tick.
3. Microtasks: process all queued items, including items queued during processing, then yield. That's why:
```
function loop() {
   Promise.resolve().then(loop)
}

loop();
```

will block execution.

### Code
Check `https://github.com/felipe-gdr/wiki/tree/master/javascript/event-loop` for a bit of code



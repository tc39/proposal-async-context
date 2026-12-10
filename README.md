# Async Context for JavaScript

Status (tracked in [#167](https://github.com/tc39/proposal-async-context/issues/167)):
- TC39: Stage 2
- WHATWG: Stage 2

Champions:

- Andreu Botella ([@andreubotella](https://github.com/andreubotella))
- Chengzhong Wu ([@legendecas](https://github.com/legendecas))
- Justin Ridgewell ([@jridgewell](https://github.com/jridgewell))
- Nicolò Ribaudo ([@nicolo-ribaudo](https://github.com/nicolo-ribaudo))

Discuss with the group and join the bi-weekly via [#tc39-async-context][]
matrix room ([Matrix Guide][]).

TC39 presentations:
- 2020-06 - [Async Context for Stage 1](https://docs.google.com/presentation/d/1c9gZv0e_3kITQI7Wwo2Cap3WviudORclE2dWsX4SIJ8) ([notes](https://github.com/tc39/notes/blob/main/meetings/2020-06/june-3.md#async-context))
- 2020-07 - [Async Context updates & for Stage 1](https://docs.google.com/presentation/d/1Ef2JI4ntkWd-M8fDqOGZGGh7CiPD05L39CZRSv1II_0) ([notes](https://github.com/tc39/notes/blob/main/meetings/2020-07/july-23.md#async-context-updates--for-stage-1))
- 2023-01 - [Async Contexts for Stage 1](https://docs.google.com/presentation/d/1yw4d0ca6v2Z2Vmrnac9E9XJFlC872LDQ4GFR17QdRzk) ([notes](https://github.com/tc39/notes/blob/main/meetings/2023-01/feb-01.md#async-context-for-stage-1))
- 2023-03 - [Async Context for Stage 2](https://docs.google.com/presentation/d/1LLcZxYyuQ1DhBH1htvEFp95PkeYM5nLSrlQoOmWpYEI) ([notes](https://github.com/tc39/notes/blob/main/meetings/2023-03/mar-23.md#async-context))
- 2023-05 - [AsyncContext Stage 2 updates](https://docs.google.com/presentation/d/19P-06rk263L1xcPsjGAx6qld0b62iIHhwO0kpTa73Wo) ([notes](https://github.com/tc39/notes/blob/main/meetings/2023-05/may-17.md#asynccontext-stage-2-updates))
- 2023-09 - [AsyncContext update](https://docs.google.com/presentation/d/12A3LYlqgzmqRqE0mJ47GRWB6uKlqoFXiWE9gsxpRje4) ([notes](https://github.com/tc39/notes/blob/main/meetings/2023-09/september-27.md#asynccontext-update))
- 2024-04 - [AsyncContext Stage 2 updates](https://docs.google.com/presentation/d/1ok6fX9PN3XEv9ZwffrDzJX24uuiNrkGDZN-KgGwGkc0) ([notes](https://github.com/tc39/notes/blob/main/meetings/2024-04/april-09.md#asynccontext-stage-2-updates))
- 2024-07 - [AsyncContext update](https://docs.google.com/presentation/d/1FlPdrStgDUzl_AGvZpxnnZZANicfLZlXiZVYpgo_UPg) ([notes](https://github.com/tc39/notes/blob/main/meetings/2024-07/july-29.md#asynccontext-presenter-chengzhong-wu-andreu-botella))
- 2024-10 - [AsyncContext updates](https://docs.google.com/presentation/d/1DZXqdY-J4DBNCBfEmTNUbkhm2iSgRZj1ez3MM6dReKc) ([notes](https://github.com/tc39/notes/blob/main/meetings/2024-10/october-09.md#asynccontext-updates))
- 2024-12 - [AsyncContext request for Stage 2.7 reviewers](https://docs.google.com/presentation/d/14DxgoHhTL7tzJpcu94y70USeXT9jlkF2k6lJDI720Kc) ([notes](https://github.com/tc39/notes/blob/main/meetings/2024-12/december-02.md#asynccontext-request-for-stage-27-reviewers))
- 2025-04 - [AsyncContext Stage 2 update](https://docs.google.com/presentation/d/1YkSQIWxCQCLSe1WKFWpndEd-gdf9coE1HRYa_v_z5J0) ([notes](https://github.com/tc39/notes/blob/main/meetings/2025-04/april-14.md#asynccontext-stage-2-update))
- 2025-05 - [AsyncContext web integration brainstorming](https://docs.google.com/presentation/d/1yBtSvF5z3P4PliB2NziYzm90d27keiX2P9-MfoDvpJs) ([notes](https://github.com/tc39/notes/blob/main/meetings/2025-05/may-28.md#asynccontext-web-integration-brainstorming))
- 2025-07 - [AsyncContext web integration update](https://docs.google.com/presentation/d/1d64udRyuYplXajTCMQkGrVh2jff464_7D75dZ6pSxiE) ([notes](https://github.com/tc39/notes/blob/main/meetings/2025-07/july-28.md#asynccontext-web-integration-update))
- 2025-09 - [AsyncContext `yield*` behavior](https://docs.google.com/presentation/d/1g7Xgf9uAxv5gZYvms23m2_hP513IRYNktz0fDiE1NmA) ([notes](https://github.com/tc39/notes/blob/main/meetings/2025-09/september-23.md#asynccontext-yield))
- 2026-05 - [AsyncContext web integration status update](https://docs.google.com/presentation/d/1Q3wGg0YbYXio6lO3fzbo2gKJFiTb1t4Z1W4313CHZ3I) ([notes](https://github.com/tc39/notes/blob/main/meetings/2026-05/may-20.md#asynccontext-stage-2-web-integration-status-update))

WHATWG & friends presentations:
- 2025-06-04 - Web Engines Hackfest: [AsyncContext: trimming down the web integration](https://docs.google.com/presentation/d/132grRtKF03-uhP5G_7oNPFO06El3uZDDlb8LPQKQxaA) ([notes](https://github.com/Igalia/webengineshackfest/wiki/2025-AsyncContext:-trimming-down-the-web-integration))
- 2026-02-05 - WHATNOT: [AsyncContext events update](https://docs.google.com/presentation/d/1gac4bGDGxatZnffGa0NFKlyVetuMcHvjiIQggXQxF0k) ([notes](https://github.com/whatwg/html/issues/12134#issuecomment-3863006806))
- 2026-06-16 - Web Engines Hackfest: [AsyncContext: where are we now?](https://docs.google.com/presentation/d/1oxzXkr7MLbOJ5TQ1zdooYlCSBZhdrnVZmYR6CluO7XY) ([notes](https://github.com/Igalia/webengineshackfest/wiki/2026-AsyncContext:-where-are-we-now%3F))
- 2026-10-27 - TPAC breakout: [AsyncContext across specifications](https://docs.google.com/presentation/d/1Hv0EaK7s87h9RH3dixXRZApUUE9MUsNpgJzUA_FdP3Y) ([session](https://github.com/w3c/tpac2026-breakouts/issues/58))
- 2026-10-30 - WHATUP at TPAC: [AsyncContext update](https://docs.google.com/presentation/d/1q-dpUpCgGFoFNYJGH2buB9Fj_ScEItEIUFZCtckFeXI)
- 2026-11-12 - WHATNOT ([notes](https://github.com/whatwg/html/issues/13082#issuecomment-6836560382))
- 2026-11-26 - WHATNOT ([notes](https://github.com/whatwg/html/issues/13307#issuecomment-7362045102))

## Table of Contents

- [Introduction](#introduction)
- [Motivation](#motivation)
  - [Use cases](./USE-CASES.md) (separate document)
  - [Framework-specific use cases](./FRAMEWORKS.md) (separate document)
- [Proposed Solution](#proposed-solution)
  - [The `AsyncContext` object](#the-asynccontext-object)
    - [`AsyncContext.Variable`](#asynccontextvariable)
    - [`AsyncContext.Snapshot`](#asynccontextsnapshot)
  - [Propagation](#propagation)
    - [Promises](#promises)
    - [`async`/`await`](#asyncawait)
    - [Generators](#generators)
    - [Web APIs](./WEB-INTEGRATION.md) (separate document)
- [Examples](#examples)
- [FAQ](#faq)

## Introduction

This proposal introduces APIs to implicitly propagate a value through asynchronous
code, such as a promise continuation or async callbacks.

Compared to similar APIs [in other languages][prior-arts.md], this proposal identifies
the following features as non-goals:

1. Async tasks scheduling and interception.
1. Error handling & bubbling through async stacks.

## Motivation

When writing synchronous JavaScript code, a reasonable expectation from
developers is that values are consistently available over the life of the
synchronous execution. These values may be passed explicitly (i.e., as
parameters to the function or some nested function, or as a closed over
variable), or implicitly (extracted from the call stack, e.g., outside the scope
as a external object that the function or nested function has access to).

```javascript
function program() {
  const value = { key: 123 };

  // Explicitly pass the value to function via parameters.
  // The value is available for the full execution of the function.
  explicit(value);

  // Explicitly captured by the closure.
  // The value is available for as long as the closure exists.
  const closure = () => {
    assert.equal(value.key, 123);
  };

  // Implicitly propagated via shared reference to an external variable.
  // The value is available as long as the shared reference is set.
  // In this case, for as long as the synchronous execution of the
  // try-finally code.
  try {
    shared = value;
    implicit();
  } finally {
    shared = undefined;
  }
}

function explicit(value) {
  assert.equal(value.key, 123);
}

let shared;
function implicit() {
  assert.equal(shared.key, 123);
}

program();
```

Async/await syntax improved the ergonomics of writing asynchronous JS. It allows
developers to think of asynchronous code in terms of synchronous code. The
behavior of the event loop executing the code remains the same as in a promise
chain. However, passing code through the event loop loses _implicit_ information
from the call site because we end up replacing the call stack. In the case of
async/await syntax, the loss of implicit call site information becomes invisible
due to the visual similarity to synchronous code -- the only indicator of a
barrier is the `await` keyword. As a result, code that "just works" in
synchronous JS has unexpected behavior in asynchronous JS while appearing almost
exactly the same.

```javascript
function program() {
  const value = { key: 123 };

  // Implicitly propagated via shared reference to an external variable.
  // The value is only available only for the _synchronous execution_ of
  // the try-finally code.
  try {
    shared = value;
    implicit();
  } finally {
    shared = undefined;
  }
}

let shared;
async function implicit() {
  // The shared reference is still set to the correct value.
  assert.equal(shared.key, 123);

  await 1;

  // After awaiting, the shared reference has been reset to `undefined`.
  // We've lost access to our original value.
  assert.throws(() => {
    assert.equal(shared.key, 123);
  });
}

program();
```

The above problem existed already in promise callback-style code, but the
introduction of async/await syntax has aggravated it by making the stack
replacement almost undetectable. This problem is not generally solvable with
user land code alone. For instance, if the call stack has already been replaced
by the time the function is called, that function will never have a chance to
capture the shared reference.

```javascript
function program() {
  const value = { key: 123 };

  // Implicitly propagated via shared reference to an external variable.
  // The value is only available only for the _synchronous execution_ of
  // the try-finally code.
  try {
    shared = value;
    setTimeout(implicit, 0);
  } finally {
    shared = undefined;
  }
}

let shared;
function implicit() {
  // By the time this code is executed, the shared reference has already
  // been reset. There is no way for `implicit` to solve this because
  // because the bug is caused (accidentally) by the `program` function.
  assert.throws(() => {
    assert.equal(shared.key, 123);
  });
}

program();
```

Furthermore, the async/await syntax bypasses the userland Promises and
makes it impossible for existing tools like [Zone.js](#zonesjs) that
[instruments](https://github.com/angular/angular/blob/main/packages/zone.js/STANDARD-APIS.md)
the `Promise` to work with it without transpilation.

This proposal introduces a general mechanism by which lost implicit call site
information can be captured and used across transitions through the event loop,
while allowing the developer to write async code largely as they do in cases
without implicit information. The goal is to reduce the mental burden currently
required for special handling async code in such cases.

This proposal aims to lower the barrier for developers to instrument production applications to be able to debug real user problems, enabling the use of tracing tools to collect additional performance metrics and information about code flows. This is a widespread approach used in other programming languages, which has so far not been possible on the web due to the asynchronous nature of many web APIs. Front-end frameworks will use this proposal to reduce and automate boilerplate around attributing async code to specific components, which is currently a source of hard to debug issues.

### Use cases

- For abstract descriptions of use cases, see [USE-CASES.md](./USE-CASES.md).
- For concrete descriptions of use cases in popular front-end frameworks, see [FRAMEWORKS.md](./FRAMEWORKS.md).

## Proposed Solution

This proposal consists of two main parts:
- [the API interface](#the-asynccontext-object) that users interact with, namely the
  `AsyncContext` object. This will become part of the core ECMAScript specification.
- [propagation](#propagation) across async APIs and language features. ECMA-262 defines
  how the context propagates through promises, `async`/`await` and generators (as well as
  `FinalizationRegistry` callbacks), but most async APIs are defined by web specifications.
  How propagation should work for those is described in
  [./WEB-INTEGRATION.md](./WEB-INTEGRATION.md).

### The `AsyncContext` object

`AsyncContext` is designed as a value store for context propagation across
logically-connected sync/async code execution.

```typescript
namespace AsyncContext {
  class Variable<T> {
    constructor(options?: AsyncVariableOptions<T>);
    get name(): string;
    get(): T | undefined;
    run<R>(value: T, fn: (...args: any[])=> R, ...args: any[]): R;
  }
  interface AsyncVariableOptions<T> {
    name?: string;
    defaultValue?: T;
  }

  class Snapshot {
    constructor();
    run<R>(fn: (...args: any[]) => R, ...args: any[]): R;
    static wrap<T, R>(fn: (this: T, ...args: any[]) => R): (this: T, ...args: any[]) => R;
  }
}
```

#### `AsyncContext.Variable`

`Variable` is a container for a value that is associated with the current
execution flow. The value is propagated through async execution flows, and
can be snapshot and restored with `Snapshot`.

`Variable.prototype.run()` and `Variable.prototype.get()` sets and gets
the current value of an async execution flow.

```typescript
const asyncVar = new AsyncContext.Variable();

// Sets the current value to 'top', and executes the `main` function.
asyncVar.run("top", main);

async function main() {
  // AsyncContext.Variable is propagated on async/await.
  await Promise.resolve();
  console.log(asyncVar.get()); // => 'top'

  // AsyncContext.Variable is propagated through platform tasks.
  setTimeout(() => {
    console.log(asyncVar.get()); // => 'top'

    asyncVar.run("A", () => {
      console.log(asyncVar.get()); // => 'A'

      setTimeout(() => {
        console.log(asyncVar.get()); // => 'A'
      }, randomTimeout());
    });
  }, randomTimeout());

  // AsyncContext.Variable runs can be nested.
  asyncVar.run("B", () => {
    console.log(asyncVar.get()); // => 'B'

    setTimeout(() => {
      console.log(asyncVar.get()); // => 'B'
    }, randomTimeout());
  });

  // AsyncContext.Variable was restored after the previous run.
  console.log(asyncVar.get()); // => 'top'
}

function randomTimeout() {
  return Math.random() * 1000;
}
```

> [!TIP]
> There have been long detailed discussions on the dynamic scoping of
> `AsyncContext.Variable`. Checkout [SCOPING.md][] for more details.

The rules for how the value is propagated through promises, `async`/`await`,
generators and web APIs are described in the [Propagation](#propagation)
section.

A detailed example of use cases can be found in the
[Use Cases](./USE-CASES.md) and [Frameworks](./FRAMEWORKS.md) documents.

#### `AsyncContext.Snapshot`

`AsyncContext.Snapshot` is an advanced API that allows opaquely capturing
the current values of all `Variable`s, and execute a function at a later
time as if those values were still the current values.

`Snapshot` is useful for implementing APIs that logically "schedule" a
callback, so the callback will be called with the context that it logically
belongs to, regardless of the context under which it actually runs:

```typescript
let queue = [];

export function enqueueCallback(cb: () => void) {
  // Each callback is stored with the context at which it was enqueued.
  const snapshot = new AsyncContext.Snapshot();
  queue.push(() => snapshot.run(cb));
}

runWhenIdle(() => {
  // All callbacks in the queue would be run with the current context if they
  // hadn't been wrapped.
  for (const cb of queue) {
    cb();
  }
  queue = [];
});
```

Most web developers, even those interacting with `AsyncContext.Variable` directly,
are not expected to ever need to reach out to `AsyncContext.Snapshot`.

> [!TIP]
> A detailed explanation of why `AsyncContext.Snapshot` is a requirement can be
> found in [SNAPSHOT.md](./SNAPSHOT.md).

Note that even with `AsyncContext.Snapshot`, you can only access the value associated with
a `AsyncContext.Variable` instance if you have access to that instance. There is no way to
iterate through the entries or the `AsyncContext.Variable`s in the snapshot.

```typescript
const asyncVar = new AsyncContext.Variable();

let snapshot
asyncVar.run("A", () => {
  // Captures the state of all AsyncContext.Variable's at this moment.
  snapshot = new AsyncContext.Snapshot();
});

asyncVar.run("B", () => {
  console.log(asyncVar.get()); // => 'B'

  // The snapshot will restore all AsyncContext.Variable to their snapshot
  // state and invoke the wrapped function. We pass a function which it will
  // invoke.
  snapshot.run(() => {
    // Despite being lexically nested inside 'B', the snapshot restored us to
    // to the snapshot 'A' state.
    console.log(asyncVar.get()); // => 'A'
  });
});
```

##### `AsyncContext.Snapshot.wrap`

`AsyncContext.Snapshot.wrap` is a helper which captures the current values of all
`Variable`s and returns a wrapped function. When invoked, this wrapped function
restores the state of all `Variable`s and executes the inner function.

```typescript
const asyncVar = new AsyncContext.Variable();

function fn() {
  return asyncVar.get();
}

let wrappedFn;
asyncVar.run("A", () => {
  // Captures the state of all AsyncContext.Variable's at this moment, returning
  // wrapped closure that restores that state.
  wrappedFn = AsyncContext.Snapshot.wrap(fn)
});


console.log(fn()); // => undefined
console.log(wrappedFn()); // => 'A'
```

You can think of this as a more convenient version of `Snapshot`, where only a
single function needs to be wrapped. It also serves as a convenient way for
consumers of libraries that don't support `AsyncContext` to ensure that function
is executed in the correct execution context.

```typescript
// User code that uses a legacy library
const asyncVar = new AsyncContext.Variable();

function fn() {
    return asyncVar.get();
}

asyncVar.run("A", () => {
    defer(fn); // setTimeout schedules during "A" context.
})
asyncVar.run("B", () => {
    defer(fn); // setTimeout is not called, fn will still see "A" context.
})
asyncVar.run("C", () => {
    const wrapped = AsyncContext.Snapshot.wrap(fn);
    defer(wrapped); // wrapped callback captures "C" context.
})


// Some legacy library that queues multiple callbacks per macrotick
// Because the setTimeout is called a single time per queue batch,
// all callbacks will be invoked with _that_ context regardless of
// whatever context is active during the call to `defer`.
const queue = [];
function defer(callback) {
    if (queue.length === 0) setTimeout(processQueue, 1);
    queue.push(callback);
}
function processQueue() {
    for (const cb of queue) {
        cb();
    }
    queue.length = 0;
}
```

### Propagation

The context is implicitly propagated through the async operations defined by
the language, described in this section. Hosts are expected to use the
infrastructure in this proposal to allow tracking also other ways to schedule
jobs on the event loop (such as `setTimeout`), to maximize the utility of
the feature. We describe the needed integration with web platform APIs in
the [web integration document](./WEB-INTEGRATION.md).

As a general rule, a callback runs in the context that was active when the API
that causes it to run was called (i.e. at "call time"). For example,
`setTimeout(cb)` runs `cb` in the context in which `setTimeout` was called, and
an event listener for an event dispatched with `dispatchEvent()` runs in the
context in which `dispatchEvent()` was called (and not in the one in which
the listener was added with `addEventListener()`, which we'd call "registration
time"). This matches the behavior you'd get if these APIs were implemented in
JavaScript using only promises and callbacks.

#### Promises

Promise reaction callbacks run in the context that was active when `.then()`,
`.catch()` or `.finally()` was called:

```typescript
const asyncVar = new AsyncContext.Variable();

let resolve;
const promise = new Promise((r) => {
  resolve = r;
});

asyncVar.run("A", () => {
  promise.then(() => {
    console.log(asyncVar.get()); // => 'A'
  });
});

resolve();
```

#### `async`/`await`

An `async` function starts running synchronously in the context of its caller.
Each `await` then resumes the function in the same context that was active
before the `await`: the value of an `AsyncContext.Variable` observed by an
`async` function's body never changes across `await`s.

```typescript
const asyncVar = new AsyncContext.Variable();

async function main() {
  console.log(asyncVar.get()); // => 'A'

  await somethingAsync();
  console.log(asyncVar.get()); // => 'A'

  await asyncVar.run("B", async () => {
    await somethingAsync();
    console.log(asyncVar.get()); // => 'B'
  });

  console.log(asyncVar.get()); // => 'A'
}

asyncVar.run("A", main);

console.log(asyncVar.get()); // => undefined
```

#### Generators

Generators and async generators propagate `AsyncContext` similarly to async
functions: the generator body always runs in the context that was active when
the generator was created, which is kept unchanged across `yield` and `yield*`
points.

```typescript
const asyncVar = new AsyncContext.Variable();

function* gen() {
  console.log(asyncVar.get());
  yield;
  console.log(asyncVar.get());
}

// The generator captures the "A" context when it is created.
const it = asyncVar.run("A", () => gen());

asyncVar.run("B", () => it.next()); // => 'A'
asyncVar.run("C", () => it.next()); // => 'A'
```

```typescript
const asyncVar = new AsyncContext.Variable();

async function* gen() {
  await Promise.resolve();
  console.log(asyncVar.get()); // => 'A'
  yield;
  await Promise.resolve();
  console.log(asyncVar.get()); // => 'A'
}

const it = asyncVar.run("A", () => gen());

asyncVar.run("B", async () => {
  await it.next();
  await it.next();
});
```

If a generator needs the context of its consumer, the consumer can capture an
`AsyncContext.Snapshot` and pass it in explicitly, for example as the argument
to `.next()`.

Manually-written iterators (which are just plain objects with plain
`.next()`/`.return()`/`.throw()` methods) can replicate the same behavior by
capturing an `AsyncContext.Snapshot` when the iterator is created.

While a generator is paused in a `yield*` expression, calls to its
`.next()`/`.throw()`/`.return()` methods are forwarded to the inner iterator in
the context of their caller, and the generator's context is only restored once
the `yield*` expression completes. If the inner iterator is itself a generator,
it will do its own snapshotting and thus not expose that context (which is however
visible to manually written iterators).

## Examples

### Determine the initiator of a task

Application monitoring tools like OpenTelemetry save their tracing spans in the
`AsyncContext.Variable` and retrieve the span when they need to determine what started
this chain of interaction.

These libraries can not intrude the developer APIs for seamless monitoring. The
tracing span doesn't need to be manually passing around by usercodes.

```typescript
// tracer.js

const asyncVar = new AsyncContext.Variable();
export function run(cb) {
  // (a)
  const span = {
    startTime: Date.now(),
    traceId: randomUUID(),
    spanId: randomUUID(),
  };
  asyncVar.run(span, cb);
}

export function end() {
  // (b)
  const span = asyncVar.get();
  span?.endTime = Date.now();
}
```

```typescript
// my-app.js
import * as tracer from "./tracer.js";

button.onclick = (e) => {
  // (1)
  tracer.run(() => {
    fetch("https://example.com").then((res) => {
      // (2)

      return processBody(res.body).then((data) => {
        // (3)

        const dialog = html`<dialog>
          Here's some cool data: ${data} <button>OK, cool</button>
        </dialog>`;
        dialog.show();

        tracer.end();
      });
    });
  });
};
```

In the example above, `run` and `end` don't share same lexical scope with actual
code functions, and they are capable of async reentrance thus capable of
concurrent multi-tracking.

### Transitive task attribution

User tasks can be scheduled with attributions. With `AsyncContext.Variable`, task
attributions are propagated in the async task flow and sub-tasks can be
scheduled with the same priority.

```typescript
const scheduler = {
  asyncVar: new AsyncContext.Variable(),
  postTask(task, options) {
    // In practice, the task execution may be deferred.
    // Here we simply run the task immediately.
    return this.asyncVar.run({ priority: options.priority }, task);
  },
  currentTask() {
    return this.asyncVar.get() ?? { priority: "default" };
  },
};

const res = await scheduler.postTask(task, { priority: "background" });
console.log(res);

async function task() {
  // Fetch remains background priority by referring to scheduler.currentTask().
  const resp = await fetch("/hello");
  const text = await resp.text();

  scheduler.currentTask(); // => { priority: 'background' }
  return doStuffs(text);
}

async function doStuffs(text) {
  // Some async calculation...
  return text;
}
```

### User-land queues

User-land queues can be implemented with `AsyncContext.Snapshot` to propagate
the values of all `AsyncContext.Variable`s without access to any of them. This
allows the user-land queue to be implemented in a way that is decoupled from
consumers of `AsyncContext.Variable`.

```typescript
// The scheduler doesn't access to any AsyncContext.Variable.
const scheduler = {
  queue: [],
  postTask(task) {
    // Each callback is stored with the context at which it was enqueued.
    const snapshot = new AsyncContext.Snapshot();
    queue.push(() => snapshot.run(task));
  },
  runWhenIdle() {
    // All callbacks in the queue would be run with the current context if they
    // hadn't been wrapped.
    for (const cb of this.queue) {
      cb();
    }
    this.queue = [];
  }
};

function userAction() {
  scheduler.postTask(function userTask() {
    console.log(traceContext.get());
  });
}

// Tracing libraries can use AsyncContext.Variable to store tracing contexts.
const traceContext = new AsyncContext.Variable();
traceContext.run("trace-id-a", userAction);
traceContext.run("trace-id-b", userAction);

scheduler.runWhenIdle();
// The userTask will be run with the trace context it was enqueued with.
// => 'trace-id-a'
// => 'trace-id-b'
```

### Running code in the context of a generator's consumer

Generators run in the context in which they were created, regardless of the
context in which they are iterated. A generator can still run code in the
context of its consumer, for example to call a callback as if the consumer
called it directly, by delegating with [`yield*`](#generators) to a manually-written
iterator that captures an `AsyncContext.Snapshot` when its `.next()` method is
called.

```typescript
const asyncVar = new AsyncContext.Variable();

function* gen() {
  const [value, outerSnapshot] = yield* withOuterSnapshot("hi");

  console.log(asyncVar.get()); // => 'A'
  outerSnapshot.run(() => {
    console.log(asyncVar.get()); // => 'B'
  });
}

const it = asyncVar.run("A", () => gen());

it.next(); // => { value: 'hi', done: false }
asyncVar.run("B", () => it.next("there"));

function withOuterSnapshot(yieldValue) {
  let done = false;
  return {
    [Symbol.iterator]: () => ({
      next(v) {
        if (!done) {
          done = true;
          return { value: yieldValue, done: false };
        }
        return { value: [v, new AsyncContext.Snapshot()], done: true };
      },
    }),
  };
}
```

## FAQ

### Are there any prior arts?

Please checkout [prior-arts.md][] for more details.

### Why take a function in `run`?

The `Variable.prototype.run` and `Snapshot.prototype.run` methods take a
function to execute because it ensures async context variables
will always contain consistent values in a given execution flow. Any modification
must be taken in a sub-graph of an async execution flow, and can not affect
their parent or sibling scopes.

```typescript
const asyncVar = new AsyncContext.Variable();
asyncVar.run("A", async () => {
  asyncVar.get(); // => 'A'

  // ...arbitrary synchronous codes.
  // ...or await-ed asynchronous calls.

  // The value can not be modified at this point.
  asyncVar.get(); // => 'A'
});
```

This increases the integrity of async context variables, and makes them
easier to reason about where a value of an async variable comes from.

### How does `AsyncContext` interact with built-in schedulers?

Any time a scheduler (such as `setTimeout`, `addEventListener`, or
`Promise.prototype.then`) runs a user-provided callback, it must choose which
snapshot to run it in. While userland schedulers are free to make any choice
here, this proposal adopts a convention that built-in schedulers will always run
callbacks in the snapshot that was active when the callback was passed to the
built-in (i.e. at "registration time"). This is equivalent to what would happen
if the user explicitly called `AsyncContext.Snapshot.wrap` on all callbacks
before passing them.

This choice is the most consistent with the function-scoped structure that
results from `run` taking a function, and is also the most clearly-defined
option among the possible alternatives.  For instance, many event listeners
may be initiated either programmatically or through user interaction; in the
former case there may be a more recently relevant snapshot available, but it's
inconsistent across different types of events or even different instances of the
same type of event. On the other hand, passing a callback to a built-in function
happens at a very clearly defined time.

Another advantage of registration-time snapshotting is that it is expected to
reduce the amount of intervention required to opt out of the default snapshot.
Because `AsyncContext` is a subtle feature, it's not reasonable to expect every
web developer to build a complete understanding of its nuances. Moreover, it's
important that library users should not need to be aware of the nature of the
variables that library implementations are implicitly passing around. It would
be harmful if common practices emerged that developers felt they needed to wrap
their callbacks before passing them anywhere. The primary means to have a
function run in a different snapshot is to call `Snapshot.wrap`, but this
will be idempotent when passing callbacks to built-ins, making it both less
likely for this common practice to begin in the first place, and also less
harmful when it does happen unnecessarily.

### What if I need access to the snapshot from a more recent cause?

The downside to registration-time snapshotting is that it's impossible to opt
_out_ of the snapshot restoration to access whatever the snapshot would have
been _before_ it was restored. Use cases where this snapshot is more relevant
include

- programmatically-dispatched events whose handlers are installed at application
  initialization time
- unhandled rejection handlers are a specific example of the above
- tracing execution flow, where one task "follows from" a sibling task

As explained above, the alternative snapshot choices are much more specific to
the individual use case, but they can be made available through side channels.
For instance, web specifications could include that certain event types will
expose an `originSnapshot` property (actual name to be determined) on the event
object containing the active `AsyncContext.Snapshot` from a specific point in
time that initiated the event.

Providing these additional snapshots through side channels has several benefits
over switching to them by default, or via a generalized "previous snapshot"
mechanism:

- different types of schedulers may have a variety of potential origination
  points, whose scope can be matched precisely with a well-specified side
  channel
- access via a known side channel avoids loss of idempotency when callbacks are
  wrapped multiple times (whereas a "previous snapshot" would becomes much less
  clear)
- no single wrapper method for developers to build bad habits around

[`asyncresource.runinasyncscope`]:
  https://nodejs.org/dist/latest-v14.x/docs/api/async_hooks.html#async_hooks_asyncresource_runinasyncscope_fn_thisarg_args
[#tc39-async-context]: https://matrix.to/#/#tc39-async-context:matrix.org
[Matrix Guide]: https://github.com/tc39/how-we-work/blob/main/matrix-guide.md
[solution.md]: ./SOLUTION.md
[scoping.md]: ./SCOPING.md
[prior-arts.md]: ./PRIOR-ARTS.md
































































































































































































































# @drylikov/once-event-promise


<p>
  <a href="https://github.com/drylikov/once-event-promise/actions/workflows/ci.yml">
    <img src="https://github.com/drylikov/once-event-promise/actions/workflows/ci.yml/badge.svg" alt="CI" />
  </a>
  <a href="https://github.com/drylikov/once-event-promise/blob/main/LICENSE">
    <img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="License: MIT" />
  </a>
  <a href="https://www.typescriptlang.org/">
    <img src="https://img.shields.io/badge/TypeScript-Ready-blue.svg" alt="TypeScript" />
  </a>
</p>


### Creates a Promise that waits for a single event

## Installation

Install with `npm`:

```bash
npm install @drylikov/once-event-promise
```

Or with `pnpm`:

```bash
pnpm add @drylikov/once-event-promise
```

## API

### `once(emitter: EventEmitter, name: string, opts?: OnceOptions): Promise<[...Args]>`

Creates a Promise that waits for event `name` to occur on `emitter`, and resolves
the promise with an array of the values provided to the event handler. If an
`error` event occurs before the event specified by `name` (and `name` is not
`'error'`), then the Promise is rejected with the error argument.

```typescript
import once from '@drylikov/once-event-promise';
import { EventEmitter } from 'events';

const emitter = new EventEmitter();

setTimeout(() => {
	emitter.emit('foo', 'bar');
}, 100);

const [result] = await once(emitter, 'foo');
console.log({ result });
// { result: 'bar' }
```

#### Promise Strong Typing

The main feature that this module provides over other "once" implementations is that
the Promise that is returned is _**strongly typed**_ based on the type of `emitter`
and the `name` of the event. Some examples are shown below.

_The process "exit" event contains a single number for exit code:_

```typescript
const [code] = await once(process, 'exit');
//     ^ number
```

_A child process "exit" event contains either an exit code or a signal:_

```typescript
import { spawn } from 'child_process';

const child = spawn('echo', []);
const [code, signal] = await once(child, 'exit');
//     ^ number | null
//           ^ string | null
```

_A forked child process "message" event is type `any`, so you can cast the Promise directly:_

```typescript
import { fork } from 'child_process';

const child = fork('file.js');

// With `await`
const [message, _]: [WorkerPayload, unknown] = await once(child, 'message');

// With Promise
const messagePromise: Promise<[WorkerPayload, unknown]> = once(child, 'message');

// Better yet would be to leave it as `any`, and validate the payload
// at runtime with e.g. `ajv` + `json-schema-to-typescript`
```

_If the TypeScript definition does not contain an overload for the specified event name, then the Promise will have type `unknown[]` and your code will need to narrow the result manually:_

```typescript
interface CustomEmitter extends EventEmitter {
	on(name: 'foo', listener: (a: string, b: number) => void): this;
}

const emitter: CustomEmitter = new EventEmitter();

// "foo" event is a defined overload, so it's properly typed
const fooPromise = once(emitter, 'foo');
//    ^ Promise<[a: string, b: number]>

// "bar" event is not a defined overload, so it gets `unknown[]`
const barPromise = once(emitter, 'bar');
//    ^ Promise<unknown[]>
```

### OnceOptions

- `signal` - `AbortSignal` instance to unbind event handlers before the Promise has been fulfilled.

## Contributing

See [CONTRIBUTING.md](./CONTRIBUTING.md) for guidelines on how to contribute.

## License

[MIT](./LICENSE) © [Denis Rylikov](https://github.com/drylikov)

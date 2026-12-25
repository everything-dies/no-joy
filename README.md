# no-joy

**When the build hands a component its inputs, the editor goes blind. This is a Vite plugin with a twin inside the TypeScript server, so the editor sees what the build injects.**

> An experiment from February 2026: six days and 42 commits of code. It is not maintained, it is not on npm, and it will not go further. The idea lives on in [death-by-a-thousand-cuts](https://github.com/everything-dies/death-by-a-thousand-cuts).

**[Open the sandbox](https://everything-dies.github.io/no-joy/)**

## The idea

A React component is not a file. It is a folder. Each file in the folder holds one concern, and the build composes them into a working component.

```
components/widgets/button/
  index.tsx            the view
  async.ts             what it can ask for
  i18n.ts              its words, with i18n/<locale>.json beside it
  placeholder.tsx      what shows while it waits
  error.tsx            what shows when it breaks
  skins/<name>.ts      how it looks
  [routes]/[name]/     its child routes, one folder each
```

The view is a plain function. It imports none of its siblings. It destructures what the folder gives it:

```tsx
// components/widgets/button/index.tsx
export default ({ click, i18n }) => (
  <div>
    <button onClick={click}>{i18n.content}</button>
    {click.loading && <p>{i18n.fallback}</p>}
    {click.error && (
      <button onClick={click.error.retry}>{i18n.error.actions.retry}</button>
    )}
  </div>
)
```

```ts
// components/widgets/button/async.ts
export const click =
  ({ services }) =>
  () =>
    services.users.getAll()
```

`click` reaches the view as a function that carries its own state: `click.loading`, `click.error`, `click.data`. A state machine keeps that state, and it drops an answer that arrives after a newer call. Nobody wrote a hook for any of it.

## The unusual part

Look at the view again. It has no type annotation. The editor still completes `click.error.retry` and `i18n.error.actions.retry`.

A plugin for the TypeScript server does that ([`src/ts-plugin/index.ts`](src/ts-plugin/index.ts)). When the editor asks for the text of a view file, the plugin answers with the same text plus a type on the view's first parameter. It builds that type from the sibling files: the handlers that `async.ts` exports and the shape that `i18n.ts` returns. The file on disk never changes.

[`scripts/typecheck.ts`](scripts/typecheck.ts) does the same on the command line, so the type check agrees with the editor.

## Where to look

- [`src/plugin/`](src/plugin): the Vite plugin. `scanner.ts` reads the folders, `codegen.ts` writes the wrapper of each component, and `inject-types.ts` builds the types.
- [`src/ts-plugin/`](src/ts-plugin): the TypeScript server plugin.
- [`src/runtime/`](src/runtime): clients, services and the provider. A service is a function that receives the clients. A handler is a function that receives the services.
- [`sandbox/`](sandbox): a small app that uses all of it.
- [`.idea/`](.idea): the design notes, written as RFCs.

## Where it stopped

The views are not free of hooks. In the sandbox, two views call `useEffect` to load their lists, and another calls `useParams`. Taking those last hooks out of product code is what came next.

In December 2026 the idea became [death-by-a-thousand-cuts](https://github.com/everything-dies/death-by-a-thousand-cuts): the same folder with more layers (state, handlers, forms, access rules, flags), and product code that calls no hooks at all.

## The road

One idea, tried again and again: a component is a folder, each concern is a file, and the wiring is not the developer's job.

| Year | Attempt | What it tried |
|---|---|---|
| 2018 | [architecture](https://github.com/fernandocamargo/architecture) | The folder, wired by hand |
| 2020 | [titd](https://github.com/fernandocamargo/titd) | The first macro: translations named after their folder |
| 2021 | [butws](https://github.com/fernandocamargo/butws) | One macro and one core for the whole component |
| 2021 | [uniform](https://github.com/fernandocamargo/uniform) | A macro that writes a form field's props |
| 2021 | [heatug](https://github.com/fernandocamargo/heatug) | The app's root as a macro |
| 2022 | [Lab](https://gist.github.com/fernandocamargo/044f133b2152e30dc37c2a608535bbb0), a gist | Seven files, one lazy component |
| 2023 | [sankara](https://github.com/fernandocamargo/sankara) | State from folders. Two stubs |
| 2023 | [swc.ts](https://gist.github.com/fernandocamargo/93a351e50c6733b607b76508a17e858d) and [🧠.ts](https://gist.github.com/fernandocamargo/d0114fdd16b3f192c8490aad8119c674), two gists | The folder names the component. 31 lines that assemble one |
| 2025 | [nodh-sandbox](https://github.com/fernandocamargo/nodh-sandbox) | A shadow root, a lazy render, a skin chosen by a setting |
| 2025 | [flesh-cage](https://github.com/everything-dies/flesh-cage) | That hunch as a styling library |
| **2026** | **[no-joy](https://github.com/everything-dies/no-joy)** | **A Vite plugin, and a TypeScript server plugin that types what it injects. You are here** |
| 2026 | [death-by-a-thousand-cuts](https://github.com/everything-dies/death-by-a-thousand-cuts) | The framework. Try it in [Stockroom](https://fernandocamargo.github.io/framework-demo/) |

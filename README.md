# JSDoc `@extends` is ignored on a call-expression heritage in TypeScript 7

`/** @extends {Base<string>} */ class X extends Base.extend() {}` loses its type arguments under
`typescript@7.1.0-dev.20260826.1`. `typescript@6.0.2` honors the tag.

## Run

```sh
npm install
npm run test:6   # clean
npm run test:7   # repro.js(18,23): error TS8026: Expected Base<T> type arguments; provide these with an '@extends' tag.
```

Both scripts type-check `repro.js` with the same `tsconfig.json`.

## Files

- `repro.js`: one class with an identifier heritage (`extends Base`) and one with a call-expression
  heritage (`extends Base.extend()`). Both carry `/** @extends {Base<string>} */`.
- `tsconfig.json`: `allowJs`, `checkJs`, `strict`, `noEmit`.

Filed as a microsoft/typescript-go issue. Written by Claude Code on behalf of
[@NullVoxPopuli](https://github.com/NullVoxPopuli).

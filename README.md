# oxfmt nested config ignorePatterns reproduction

This repository demonstrates a difference in `ignorePatterns` behavior between an automatically discovered root `oxfmt.config.ts` and the same config passed explicitly from a nested folder.

## Files

- `oxfmt.config.ts` ignores `test.js`.
- `configs/oxfmt.config.ts` is a duplicate config that also ignores `test.js`.
- `test.js` is intentionally left unformatted.

## Setup

```sh
pnpm install
```

## Reproduction

Run the root config check:

```sh
pnpm run check:root
```

This passes because the root config ignores `test.js`.

Run the nested config check:

```sh
pnpm run check:nested
```

This fails because `test.js` is checked even though `configs/oxfmt.config.ts` contains the same `ignorePatterns: ["test.js"]` entry.

## Expected behavior

Both commands should ignore `test.js`, because both config files explicitly list `test.js` in `ignorePatterns`.

## Observed behavior

The root config command passes, while the nested config command reports formatting issues in `test.js`.

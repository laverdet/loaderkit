# @loaderkit/ts

## 2.2.2

### Patch Changes

- e517d51: fix failing resolve from non-existent path

## 2.2.1

### Patch Changes

- 32890a6: fix dual package failure in bundler mode

## 2.2.0

### Minor Changes

- 023256f: migrate from `module.register` to `module.registerHooks`
- 8c932bb: delegate transpilation to nodejs' built-in type stripper when `erasableSyntaxOnly` is set

## 2.1.1

### Patch Changes

- f4b4867: Fix resolution of certain ESM+CJS dual-published packages
- Updated dependencies [220b7f2]
  - @loaderkit/resolve@1.0.4

## 2.1.0

### Minor Changes

- d9a0ecd: Basic `rootDirs` support

### Patch Changes

- Updated dependencies [27e5175]
- Updated dependencies [09e29ed]
- Updated dependencies [944c1a8]
- Updated dependencies [d863663]
  - @loaderkit/resolve@1.0.3

## 2.0.1

### Patch Changes

- 4cf2cc2: Resolve JSON to source

## 2.0.0

### Patch Changes

- b5e22f5: Dynamic import & dynohot fixes
- 4231360: Resolution overhaul
- e01c52c: Fix loader in nodejs v22.10.0

## 1.0.0

### Major Changes

- c7d8280: Initial release

# schemeit

## 1.2.2

### Patch Changes

- cd287dd: Include CHANGELOG.md in the published package
- cd287dd: Drop the excess that ends up in the release, only publish dist folder contents

## 1.2.1

### Patch Changes

- f59d783: Fix crash when the request is empty by validating it as an empty obj `{}`
- 9917a6f: Fix README example to actually work lol
- f59d783: Fix crash where there's no body or body parser by a quick nullish coalsece check at the same time as checking keys
- f59d783: Stop prototype keys like `__proto__` and `constructor` bypassing `noExtraElements`, and stop schema fields like `toString` reading inherited values
- 9917a6f: Removed `express` from runtime dependencies
- 9917a6f: Only read validators from the schema object's own keys, ignoring inherited properties

## 1.2.0

### Minor Changes

- e33376b: minor refactor and expanded on element validation with optional returns

## 1.1.2

### Patch Changes

- 81d7363: fixed readme

## 1.1.1

### Patch Changes

- b396457: renamed import to new name

## 1.1.0

### Minor Changes

- ce8bdef: added options and updated readme

## 1.0.0

### Major Changes

- 3d702e6: changed to use validator functions instead of objects to improve developer experience

## 0.1.1

### Patch Changes

- 59d2d6e: patched in support for all request payload types

## 0.1.0

### Minor Changes

- e2bb50c: Lifted and shifted from my person projects

Reproduce the issue:

- Install current version of fossa-cli, tested with version 3.15.3
- (Install corepack to have it automatically use the specified pnpm versions from the package.json files)
- Install dependencies and update lockfile using `pnpm install`
- (Clean up lockfiles between switching versions to make sure that the lockfile version matches the pnpm version)
- Run fossa using: `fossa analyze --output --include-unused-deps --debug --strict`
- Observe differences between lockfile versions 6.0 and 9.0

Tested with environment:

- pnpm versions see package files
  - pnpm@10.28.0
  - pnpm@8.15.9
- fossa version:
```
fossa --version
fossa-cli version 3.15.3 (revision d8de84e338c7 compiled with ghc-9.8)
```

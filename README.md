Reproduce the issue:

- Install dependencies and update lockfile using `pnpm install`
- Run fossa using: `fossa analyze --output --include-unused-deps --debug --strict`
- Observe differences between lockfile versions 6.0 and 9.0

Tested with:

- pnpm versions see package files
- fossa version:
```
fossa --version
fossa-cli version 3.15.3 (revision d8de84e338c7 compiled with ghc-9.8)
```

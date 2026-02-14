# Creating a new module

Each module lives in `modules/<module-name>/` and is an independent npm package.

## Quick start

```bash
mkdir modules/<module-name>
cd modules/<module-name>
npm init -y
```

## Expected structure

```
modules/<module-name>/
├── package.json        # Module-specific dependencies and scripts
├── tsconfig.json       # Extends ../../tsconfig.base.json
├── src/
│   └── index.ts
└── tests/
    └── index.test.ts
```

## Module tsconfig.json template

```json
{
  "extends": "../../tsconfig.base.json",
  "compilerOptions": {
    "outDir": "./dist",
    "rootDir": "./src"
  },
  "include": ["src"]
}
```

## Commands

From the repo root:

```bash
# Run a script in a specific module
npm run dev -w modules/<module-name>

# Run all modules' tests
npm test

# Run one module's tests
npm test -w modules/<module-name>
```

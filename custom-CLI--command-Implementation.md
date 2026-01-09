# Custome CLI command implementation

## 1. Define entry point inside `bin/`
- use `shebang`
- write the logic that should run when the command is invoked

```js
#!/usr/bin/env node

import yargs from 'yargs';
import { hideBin } from 'yargs/helpers';
import { init } from '../controllers/init.js';

yargs(hideBin(process.argv))
    .command("init", "Initialize new repository", {}, init)
    .demandCommand(1, "You need at least one command before moving on")
    .help().argv;
//...
```

## 2. Register entry file in `package.json`
```json
// ...
  "bin": {
    "siya": "./bin/siya.js"
  },
// ...
```

## 3. Link the CLI globally
`npm link` creates a global, executable reference to the local package so its `bin` commands become real OS commands.
```bash
npm link # development
```

```bash
npm install -g siya # if published to npm (users)
```

## 4. Usage
```bash
siya
# should show help commands
```

```bash
siya init # run init command
```
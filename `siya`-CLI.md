# Index File workflow

The index file `bin/siya.js` specifies on what command what file to execute and holds the responsibility to pass the control to respective handlers.

Example workflow :
```js
yargs(hideBin(process.argv))
    .command("init", "Initialize new repository", {}, init)
    .command("add <file>", "Add the file to staging area", (yargs) => {
        yargs.positional("file", {
            describe: "Path of the file to add",
            type: "string"
        })
    }, (argv) => {
        add(argv.file)
    })
    .demandCommand(1, "You need at least one command before moving on")
    .help()
    .parse()
```

1. Command specification - `add <file>`
2. Command description - `"Add the file to staging area"`
3. Taking and passing arguments to handler.

---

# Usage [Yargs](https://www.npmjs.com/package/yargs)
For building interactive command line tools by parsing arguments.

- `hideBin`
    - read and parse arguments

- [`process.argv`](https://nodejs.org/docs/latest/api/process.html#processargv) from Node
    - returns array containing command line arguments
    - array starts with 2 extra elements: `process.execPath` and the path to the JavaScript file being executed.

- `hideBin(process.argv)`
    - the fnx takes `process.argv` array and then does slice logic for the array (to ignore the first 2 values) so that it contain only the argument passed by user.

- `yargs()` 
    - command line args parser
    - so after `hideBin(process.argv)` slicing, it only sees the argument passed (i.e filtered out unwanted Node-specific entries).

- `.command(cmd, cmd desc, builder, handler)`
    - `cmd` - the command keyword to match
    - `cmd desc` - the entered command helper text
    - `handler` - only called if command matches 

- `.demandCommand()`
    - the message to be shown if number of command is not satisfacted

- `help()` 
    - to display help commands and their descriptions

- `.parse()`
    - everything we wrote from `yargs(hidBin(process.argv))` is just a registory.
    - to make them executed, we need `parse()` at the end.
    - it makes the hideBin to slice the array, the command() to match the entered command etc.

## `.command()`
```js
.command("add <file>", "Add the file to staging area", (yargs) => {
        yargs.positional("file", {
            describe: "Path of the file to add",
            type: "string"
        })
    }, (argv) => {
        add(argv.file)
    })
```

- [`.positionals()`](https://yargs.js.org/docs/#api-reference-positionalkey-opt) should be called inside a builder function

- extracting arguments - `add <file>` (<> usage)


---

## Final workflow
*after `.parse()`
1. yargs process the commands
2. matches against registered commands
    - if command exists 
        - control passed to builder and handler
    - else
        - `--help` will be provided
3. result will be shown on the CLI
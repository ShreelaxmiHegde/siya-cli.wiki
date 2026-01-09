# 'Init' command implementation

With `siya init` command :
    - a hidden folder `.siya/` created
    - inside that folder
        - `.commits/` committed files
        - `.staging/` staging file

*here `.staging/` folder is not created on init. It will be created when a file is added (`siya add file.js`) for the sake of simplicity.

- [`fs`](https://nodejs.org/api/fs.html) Nodejs module
    - to perform read, write, edit and delete operations by interacting with computer system files and folders.

- [`path`](https://nodejs.org/api/path.html) Nodejs module
    - for working with file and directory paths.
    - for accessing current directory system path

- [`process.cwd()`](https://nodejs.org/api/process.html#processcwd)
    - returns current working directory

- [`path.resolve(path1, path2)`](https://nodejs.org/api/path.html#pathresolvepaths)
    - just like concatinating paths


---

## Creating folders on `init` command invoke

```js
//...
const repoPath = path.resolve(process.cwd(), ".siya");
await fs.mkdir(repoPath, { recursive: true });
```
### Workflow :
1. `process.cwd()` will get current working dir path
2. resolve `cwd` path with the folder we want to create(`.siya`)
3. store it in repoPath
4. use `fs` module `promises` API to access file system
5. use `mkdir` API to create files/folders

---

> IMPORTANT
> Interview worthy questions 
> - Explain Node.js Architecture
> - What are Blocking(sync) and non-Bloking(async) requests

fs.statSync('file.js') - gives file statistics like modification, creation dates/times; ids etc.

fs.writeFileSync("./text.txt", "hello") // Blocking req
fs.writeFile("./text.txt", "hello", (err, res) => {}) //non-blocking req

writeFile retruns nothing so its not possible to do `const res = fs.writeFile("./text.txt", "hello", (err, res) => {})`
it expects callback `(err) => {}`

writeFileSync returns the file so its possible to do `const res = fs.writeFile("./text.txt", "hello")`

- Node.js [process.argv](https://nodejs.org/docs/latest/api/process.html#processargv)
- JSON.stringify() //converts js vals(usually obj or arr) to json formatted string
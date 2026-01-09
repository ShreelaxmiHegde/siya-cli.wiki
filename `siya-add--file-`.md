# 'Add' command Implementation

```
siya add <file>
```
- [`path.basename(path)`](https://nodejs.org/api/path.html#pathbasenamepath-suffix)
    - returns file name in the path. Ex:`siya/index.js` -> `index.js`

- [`path.join(p1, p2)`](https://nodejs.org/api/path.html#pathjoinpaths)
    - joins all given path segments
    - Ex : 
        - p1=`C:\Users\shree\siya\.siya\.staging`, 
        - p2=`file.js` 
        - res => `C:/Users/shree/siya/.siya/.staging/file.js`

- [`fs.copyFile(src, dest)`](https://nodejs.org/api/fs.html#fspromisescopyfilesrc-dest-mode)
    - the file in src path will be copied and stored in dest path
    - if any file exist with the same name, then contents will be overrided
    - > [!WARNING]
      > even if the src URL are different but the base filenames are same, then contents will still be overrided. 
      > Ex: src1=`siya/index.js` src2=`siya/commands/index.js` -> when there is src1 present in `.staging`, and src2 is attempted to add, then src2 will override src1.

---

### Workflow :
1. create `.staging` folder inside `.siya` where all staged files are stored
2. get staged filename `path.basename(file)`
3. the file specified in 'src' will be copied and pasted in `.staging` dir [ `fs.copyFile(filepath, stagingPath)` (here, filepath will be argument sent while adding file `siya add file.js`) ]

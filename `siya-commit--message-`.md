# 'Commit' command Implementation

- [`fs.readdir(path)`](https://nodejs.org/api/fs.html#fspromisesreaddirpath-options)
    - to read all the files inside the dir

- [`fs.writeFile(file, data)`](https://nodejs.org/api/fs.html#fspromiseswritefilefile-data-options)
    - to add contents inside file

- [`new Date().toISOString()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/toISOString)
    - current date and time creation in 'YYYY-MM-DDTHH:mm:ss.sssZ' format

---

## Workflow :

1. generate commit ID
2. inside `.commits` dir create folder with commit ID as name
3. extract staged files which are inside `.staging` dir -> `fs.readdir(stagingPath)`
4. copy all files and paste it inside commits ID folder
5. create a json file and add commit data -> `fs.writeFile()`
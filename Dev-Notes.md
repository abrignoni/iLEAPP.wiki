Notes for Contributors

Consistency in Artifact Modules
- Name module files with Camel Case (ex: `myModuleCode.py`)
  - See https://www.freecodecamp.org/news/snake-case-vs-camel-case-vs-pascal-case-vs-kebab-case-whats-the-difference/
- Put the `__artifacts__` block at the top of the module code before anything else

Performance in Artifact Modules
- Make the file search pattern as specific as possible to limit the number of files returned
  - Bad: `*.plist` or `*.sqlite`
  - Still bad: `*/info.plist` or `*/db.sqlite`
  - Good: `*/Application/*/Library/Application Support/ChatFiles/*/db.sqlite*`

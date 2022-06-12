# Usage
Downloads and creates a new snapshot of the map area for the current project.
```sh
> mapsnap snap [--project <name>]
```
The command will look for a project file (mapsnap.json) in the current working directory. If the `project` option is provided, the command will look for a subfolder of the current working directory that contains that project.

# Options
### `--project`, `-p`:
When provided with this option, mapsnap will search the current working directory for a *subfolder* containing that project. 

# Aliases
`snap`, `s`

# Examples
Take the following folder structure:
```
mapsnap_projects
 |- projectA
 |   |- mapsnap.json
 |   |- projectA1.png
 |   |- projectA2.png
 |
 |- other_project
 |   |- mapsnap.json
```
Running the following commands will yield:
```bash
\mapsnap_projects> mapsnap snap  # -> This will not work, as mapsnap_projects does not contain a mapsnap.json file.
```
```bash
\mapsnap_projects> mapsnap snap -p projectA  # -> This will run and create projectA3.png in the folder of projectA.
```
```bash
\mapsnap_projects\other_project> mapsnap snap  # -> This will run and create other_project1.png in the folder of other_project.
```


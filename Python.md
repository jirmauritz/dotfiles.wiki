### Setting virtual environment
- `mkvirtualenv [name] [--no-site-packages]`
- go to the directory
- `setvirtualenv .`
- if you want to use packages, that are in the system, use `--no-site-packages` but be aware, that when more people working on the project, they do not have to have the packages you have and it fails for them

### Virtual environment settings
- in `~/.virtualenvs/[name]/lib`
- if you decide to allow system packages, remove the `no-global-site-packages.txt` from `lib` folder
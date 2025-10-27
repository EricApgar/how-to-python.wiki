Effectively dealing with the worst part of Python.

# uv
I'm trying out this package manager.

## Windows
```
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

## Linux
```
tbd
```

---

Create a config file to stop uv from auto-downloading python when you reference a version it doesn't have.
```
# Disable automatic interpreter downloads
python-downloads = "manual"

# (Optional) prefer system Pythons over uv-managed ones
python-preference = "system"
```

---

List versions of Python uv can install.  
It shows you where the version of python is if you already have it installed on your machine which is nice.
```
uv python list --all-versions
```

Install a specific version of Python.
```
uv python install <python version>
uv python install 3.12.1
```

Find where a specific version of Python is located on your system.
```
uv python find <python version> --system
uv python find 3.12.1 --system
```

Initialize a project (i.e. after cloning a repo, set up the project for management).  
In the repo top level...
```
uv init
```

For creating a general application:
```
uv init --app
```

For creating a library (something is intended to be packaged and shared with a broader audience):
```
uv ini --lib
```

### TODO: What lib vs app actually changes in generated files.

uv will create the following files:
```
├── .gitignore
├── .python-version
├── README.md
├── main.py
└── pyproject.toml
```

Create a virtual environment.
```
uv venv <env name> --python <python version>
uv venv .venv --python 3.12.1

uv venv <env name> --python <python version> --prompt <env name in shell prompt>
uv venv .venv --python 3.12.7 --prompt my-env
```

Change the version of python that is required.
1. Adjust the python version specified in ```pyproject.toml```.
    * ```requires-python = "==3.12.*"```
0. ```uv python pin 3.12.5 ``` to update the ```.python-version``` file.
    * Why ```uv sync``` won't update this and you have to change it with an additional command, I don't know.
        * It's because all minor versions are *supposed* to work together, so you typically only enforce "3.12.x", or "3.5.x", etc. And pyproject.toml defines your *global (repo/project) needs*, while the ".python-version" defines your *local wants*. If you want to play with 3.12.3, or 3.12.8, it's totally up to you. But uv will enforce the global requirement while letting you set the local environment as long as it still follows the law of pyproject.toml.
0. ```uv sync```.
    * ```uv.lock``` should now be updated.
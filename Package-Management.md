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
0. ```uv python pin <python version>``` to update the ```.python-version``` file.
    * Why ```uv sync``` won't update this and you have to change it with an additional command, I don't know.
0. ```uv sync```.
    * ```uv.lock``` should now be updated.
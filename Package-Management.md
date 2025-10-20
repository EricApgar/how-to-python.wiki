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
uv venv <env name> --prompt <desired environment name for shell prompt> --python <python version>
uv venv --prompt <desired environment name for shell prompt> --python <python version>
uv venv --prompt .venv --python 3.12
```
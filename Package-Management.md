Effectively dealing with the worst part of Python.

# uv
I'm trying out this package manager.

## Windows
```
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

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

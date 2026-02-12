Effectively dealing with the worst part of Python.

## Why use a package manager?
The following is the normal progression of working in Python and installing 3rd party packages/libraries as you slowly gain more experience with Python:

1. Install whatever you need directly into the system Python.
    * Pure chaos, as this just adds libraries to your single available system environment with complete disregard for version conflicts or whether the specific project you're working on needs them.
    * You do this when you're just trying to write your first ```hello world``` and you don't know any better.
0. Thinking Anaconda is a good idea.
    * At first, it seems like someone collecting a bunch of libraries and versioning them for you is a good thing.
    * Someone else installing and trying to manage packages for you is never the solution. 
0. Discovering Virtual Environments.
    * The perfect way for switching between different setups for different projects.
    * Manage these with pip and keep careful track of the installed libraries with ```requirements.txt```.
    * Life is good.
0. Clean local imports start requiring ```pyproject.toml```.
    * At some point during the typhoon of managing local imports, you will find yourself shipwrecked and washed upon the beach [here](https://stackoverflow.com/questions/14132789/relative-imports-for-the-billionth-time).
    * There is only one *good* way to import local packages (i.e. classes from another file within your repo) cleanly: install the project itself into the environment which gives you clean access to the elements within your project.
    * ```pyproject.toml``` is now "required".
    * Life is no longer good.
0. You Python skills grow beyond a simple ```requirements.txt```.
    * For the majority of your Python life, a well managed ```requirements.txt``` file was sufficient for 99% of what you tried to do.
    * But now you want to do advanced things like: create your own libraries, have optional library installs, create indexes for handling weird libraries like PyTorch, etc.
    * A simple ```requirements.txt``` won't get you the flexibility you need. 
0. Might as well use Astral ```uv```.
    * Given that we're starting to add files and structure to manage our repo and environments effectively, and ```uv``` uses a lot of this framework, it's a smaller jump to use uv than it was when all we needed was a simple ```requirements.txt``` file with basic libraries.
    * It works on Linux and Windows, which means no split instructions for library management. Your working process is the same everywhere!
    * It manages Python versions as well as virtual environments, which means no more working with pyenv on Linux but not on Windows, etc. Pyenv is replaced by uv.
    * It installs libraries into virtual environments more intelligently - libraries that are common in version across virtual environments are installed once at a system level instead of in every virtual environment which cuts down on size and install time.
    * Life is definitely more complex from the early days, and there's more hoops to jump through initially, but that's because you're doing more. And ultimately you save so much time and headache working with uv.
    * Life is good again.

# uv
uv is a Python package manager that also manages python itself and virtual environments. So far, I like it. There's definitely a learning curve, and it enforces some things strictly which can cause frustrating errors, but ultimately I think it does a better job at this than other tools I've come across.

## Key Command List

| Command | Action |
|-|-|
| ```uv init``` | Initialize a repo. Run inside repo. |
| ```--app``` | ...as an application. |
| ```--lib``` | ...as a library. |
|||
| ```uv python list --all-versions``` | List available versions of Python. |
| ```uv python install <version>``` | Install specific version of Python. |
| ```uv venv <env name>``` | Create a new virtual environment. |
| ```--python <version>``` | ...with this version of Python. |
| ```--prompt <name>``` | ...with this env name in the shell. |
|||
| ```uv add <package name>``` | Add a package. |
| ```uv sync --upgrade-package <package>``` | Update an already added package to latest version. |
| ```uv sync --upgrade-package <package>==<version>``` | Update an already added package to a specific version. |
| ```uv add <package>``` | Update github tracked package to latest version. |
| ```uv remove <package name>``` | Remove a package. |
| ```uv sync``` | Synchronize environment with pyproject.toml settings. |
| ```uv sync --active``` | Synchronize currently active environment with pyproject.toml settings. |
| ```uv sync --active --extra <tag>``` | Synchronize currently active environment with a set of optional libraries. |
| ```uv tree``` | See dependency tree. |
| ```uv build``` | Build as a package. |

## Installation
Before you start using uv, **make sure that you do not have pyenv installed**. It can cause problems with the activation of virtual environments. See [here](https://github.com/astral-sh/uv/issues/12544) for details. uv replaces pyenv in all functions so you shouldn't need pyenv.

Instructions [here](https://docs.astral.sh/uv/getting-started/installation/).

### Windows
```
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

### Linux
```
curl -LsSf https://astral.sh/uv/install.sh | sh
```

---

### Stop uv from auto-downloading Python versions
By default, uv will automatically download and install a needed version of Python (for example if you clone a repo and want to set up a virtual environment that reflects the repo requirements). I don't like behavior that automatically downloads applications to my system. I prefer it to error out and then tell me that it requires something which I then decide to download or not.

Create a config file located here:

### Windows
```%APPDATA%\uv\uv.toml```

### Linux
Make sure to show hidden files to see the ```.config``` folder.
```~/.config/uv/uv.toml```
  
  
Contents:  
```
# Disable automatic interpreter downloads
python-downloads = "manual"

# (Optional) prefer system Pythons over uv-managed ones
python-preference = "system"
```

## Usage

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
uv init --lib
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

# Adding Packages
This is the equivalent of ```pip install <package>```.

## Add a Standard Library
```
uv add <package_0> <package_1>
```

## Add a Library from a GitHub Repo

### At Latest Release
```
uv add git+https://github.com/YOURORG/REPO.git
```
### At Specific Release
```
uv add git+https://github.com/YOURORG/REPO.git@<release-tag>
```
**or**
```
uv add git+https://github.com/YOURORG/REPO.git --tag <release-tag>
```
Supposedly uv handles an explicit tag more appropriately.
**or**
```
uv add "<lib-name> @ git+https://github.com/YOURORG/REPO.git" --tag <release-tag>
```
uv can infer the name of the library or you can pass it explicitly. Passing it explicitly matters more when you have an optional install.


This will also create a uv.lock file.

## Adding Optional Packages
Add dependencies for your project but under an optional umbrella. Allows the user to install the library with a specific set of dependencies.

### Developer
I'm creating a project that needs lib-1 and lib-2 but only as optional installs 
```
uv add <lib-1> <lib-2> --optional <tag>
```

### User
User would install this optional set of libraries with ```uv add lib[tag]```.

## PyTorch
Installing PyTorch is a special case, both by itself and additionally because of uv. 

PyTorch can be installed in two ways:
1. With the CUDA binaries.
    * The CUDA binaries let you use the GPU.
    * This is almost always the version that you typically need.
0. Without the CUDA binaries.
    * Still useful, but if you can't use the GPU then why bother.

The version *without* CUDA exists on pypi and can be installed normally with ```uv add torch```/```pip install torch```. But the CUDA capable version is tracked on PyTorch's website. To access it, you have to add an "extra index" that basically tells your installed to "go look here for packages first". In a ```requirements.txt``` file, this would have a line like this at the top: ```--extra-index-url https://download.pytorch.org/whl/cu130```.

uv, however, has a specific method of handling extra indexes that can cause problems here. Let's say you attempted to add PyTorch with CUDA to your project via uv. In uv, ```uv add torch torchvision --extra-index-url https://download.pytorch.org/whl/cu130``` puts the PyTorch index ahead of PyPI for resolution. uv’s default index strategy is first-index: for any package name that appears on the first index found, uv will try to install from that index and stop looking elsewhere (to prevent dependency-confusion, docs [here](https://docs.astral.sh/uv/concepts/indexes/)). Sometimes, this can *expose* another library (i.e. the library is tracked at the location pointed to by the index) that has restrictions that aren't compatible with your setup and cause an error. For example, when I tried to add pytorch via ```uv add ...```, it happened to *expose* the ```markupsafe``` library (which apparently is a normal dependency of pytorch) but the exposed version needed Python 3.13 and I was running 3.12 in my virtual environment, so uv errored out saying there was an incompatibility.

#### Solution
When using uv, track PyTorch specifically in the pyproject.toml like this:
```
dependencies = [
    "transformers>=4.57.1",
    "torch",
    "torchvision"
]

[[tool.uv.index]]
name = "pytorch-cu130"  # I think you can call this name whatever, just be consistent.
url = "https://download.pytorch.org/whl/cu130"
explicit = true  # Only used for torch packages explicitly mapped below.

# Route just these packages to the PyTorch index.
[tool.uv.sources]
torch = { index = "pytorch-cu130" }
torchvision = { index = "pytorch-cu130" }
```

This sets up a specific link for a specific set of packages and let's the extra index only apply to the PyTorch packages. It's a bit wordy, but it makes a very explicit connection.

Be sure to still add ```--extra-index-url https://download.pytorch.org/whl/cu130``` to your ```requirements.txt```.

## Removing Packages
This is the equivalent of ```pip uninstall <package>``` except that this also uninstalls the unneeded dependencies instead of just the base package. TBD on whether it intelligently understands whether a library is needed just as a dependency or whether you also need it for something else (probably yes - should be what the lock file is for).

```
uv remove <package>
```


## Running

Run a python file using the environment from terminal.
```
uv run main.py
```

If there isn't a local virtual environment, then this will automatically make one and install the needed packages and then run it.

Create a virtual environment with the necessary python version and packages installed based on all the settings files.
```
uv sync
```

## Space Saving
Something about how uv tracks packages at a global level, so if you have 5 virtual environments all with pytorch but at the same version, uv uses the same package instead across all of them instead of installing a copy of pytorch at each virtual environment (which saves tons of space on your system).
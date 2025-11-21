How to create a repo that can be built as a package and installed by other projects into virtual environments.

# Referencing a Custom Package
I have a repo called "custom-package" that has a release with a .whl file for install into virtual environments and use by other repos. How do I make this a dependency for other repos that require it?

### Option 1
Point to the desired release tag for the repo. When added by uv, this will clone the repo into a temporary cache, build it, and then install it into the virtual environment. 
```
uv add "<path to GitHub repo>.git" --tag <release tag>
```
Exmaple
```
uv add "https://github.com/you/custom-package.git" --tag v0.1.0
```

### Option 2
Point to the .whl file for a specific release. When added by uv, this will install it into the virtual environment. 
```
uv add "<path to GitHub repo release .whl file>"
```
Exmaple
```
uv add "https://github.com/you/custom-package/releases/download/v0.1.0/media_tools-0.1.0-py3-none-any.whl"
```
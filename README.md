# Project Setup Steps

## Pre-Requisites
1. Install Python 3.10
2. Install UV Library
3. Set Permissions for UV
```
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```


## Project - Create Folder Structure
1. open the powershell prompt 
2. run the below commands

| Step | Action                                                    | Command / Details                                                                                                                                                                          |
| ---- | --------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 1    | Create a new project directory                            | mkdir <project-name>                                                                                                                                                                       |
| 2    | Navigate to the project folder                            | *(Assumes you cd into <project-name>)                                                                                                                                                      |
| 3    | Initialize the project using uv                           | uv init                                                                                                                                                                                    |
| 4    | Create project subfolders using the provided shell script | Refer to the shell script in the Appendix section                                                                                                                                          |
| 5    | Create required project files                             | - New-Item -Path ".\\requirements.txt" -ItemType File- New-Item -Path ".\\versions.py" -ItemType File- New-Item -Path ".\\setup.py" -ItemType File- New-Item -Path ".\\test.py" -ItemType File |
| 6    | Create an environment file                                | New-Item -Path ".\\.env" -ItemType File                                                                                                                                                    |
   
## Create environment

### Pre-Requisite
- Run the below command in vscode
  - uv pip list 
  - uv python list

### create environment
1. run the below command
   - uv python list
2. get the python version (highlighted in cyan)
   - uv venv venv --python cpython-3.12.7-windows-x86_64-none
3. activate the environment
   - .\venv\Scripts\activate.bat
4. add the below in requirements.txt
   - langchain, langchain_core
5. intall packages using uv
   - uv pip install -r requirements.txt

    

## Appendix
 
### Shell Script for Folders and File Creation

```
$folders = "config", "data", "exception", "infrastructure", "logger", "logs", "model", "notebook", "prompt", "src", "static", "templates", "tests", "utils"

foreach ($folder in $folders) {
    New-Item -ItemType Directory -Path $folder -Force
    New-Item -ItemType File -Path (Join-Path -Path $folder -ChildPath ".gitkeep") -Force
    New-Item -ItemType File -Path (Join-Path -Path $folder -ChildPath ".__init__.py") -Force
}
```
### UV

```
import shutil
print(shutil.which("uv"))
```

### UV - add Packages

```
uv add <package_name>
uv add -r requirements.txt
```

### UV - install the package through the toml 

```
uv pip install -e .
```

### UV - install the package requirements.txt

```
uv pip install -r requirements.txt
```


### StreamLit
- use the below command to run streamlit UI

```
streamlit run <file_path_of_streamlit_python_file>
```

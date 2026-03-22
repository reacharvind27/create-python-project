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

| Step | Action| Command / Details|
| :----: | :---- | :---- |
| 1 | Create a new project directory                            | mkdir #project-name# |
| 2 | Navigate to the project folder                            | *(Assumes you cd into <project-name>)                                                                     | 3    | Initialize the project using uv                           | uv init                                                                                                
| 4    | Create project subfolders using the provided shell script | Refer to the shell script in the Appendix section                                                      
| 5    | Create required project files                             | - New-Item -Path ".\\requirements.txt" -ItemType File- New-Item -Path ".\\versions.py" -ItemType File- New-Item -Path ".\\setup.py" -ItemType File- New-Item -Path ".\\test.py" -ItemType File 
| 6    | Create an environment file                                | New-Item -Path ".\\.env" -ItemType File                                                                                                                                                    
   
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

| Command            | Description                              |
| ------------------ | ---------------------------------------- |
| uv init            | Creates the pyproject.toml scaffold.     |
| uv python pin 3.12 | Pins (locks) the project to Python 3.12. |

Migration (From old Pip)

| Command                          | Description                                                   |
| -------------------------------- | ------------------------------------------------------------- |
| uv pip freeze > requirements.txt | Captures the current environment state into requirements.txt. |
| uv add -r requirements.txt       | Migrates the requirements into pyproject.toml.                |

The "Sync" Magic
| Command | Description                                                                                                                                                          |
| :-------: | :------- |
| uv sync | The key command. Reads pyproject.toml, generates uv.lock, and updates .venv to match perfectly. If any folders in .venv are deleted manually, uv sync restores them. |

Common UV Commands

| Command               | Description                                                                   |
| --------------------- | ----------------------------------------------------------------------------- |
| uv add <pkg>          | Adds a package to pyproject.toml and updates .venv immediately.               |
| uv lock               | Updates the uv.lock file without modifying installed packages.                |
| uv run <file.py>      | Runs a script using the project’s environment without activating it manually. |
| uv venv --python 3.11 | Creates a virtual environment with Python 3.11 (downloads if missing).        |


UV - Check Installation
```
import shutil
print(shutil.which("uv"))
```

UV - Add Packages
```
uv add <package_name>
uv add -r requirements.txt
```

UV - Install the Package via pyproject.toml
```
uv pip install -e .

```

UV - Install from requirements.txt

```
uv pip install -r requirements.txt
```


### StreamLit
- use the below command to run streamlit UI

```
streamlit run <file_path_of_streamlit_python_file>
```

# MINDMate – Setup and Execution Instructions

### Step 1: Install Python
Ensure Python 3.10 or later is installed.

### Step 2: Open the Project Folder
Open the MINDMate project folder in VS Code.

### Step 3: Create a Virtual Environment
Open the VS Code terminal and execute:

```bash
python -m venv .venv
```

### Step 4: Activate the Virtual Environment

For Windows:

```bash
.venv\Scripts\activate
```

### Step 5: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 6: Run the Project

Execute the project's main application file using the appropriate run command.

### Important Notes
- The `.venv` folder is intentionally excluded to reduce project size.
- The virtual environment must be recreated before running the application.
- Install all required dependencies before execution.
- Configure environment variables using the provided configuration instructions, if applicable.
# Python 3.11 Development Environment Setup Checklist (macOS)

This guide provides macOS-specific instructions for setting up a complete Python 3.11 development environment with Cursor IDE, virtual environments, pip, pytest, and Jupyter.

## Table of Contents
- [macOS Setup](#macos-setup)
- [Post-Installation Steps](#post-installation-steps)
- [Verification Checklist](#verification-checklist)
- [Troubleshooting](#troubleshooting)

---

## macOS Setup

### Prerequisites
- [ ] macOS 10.15 (Catalina) or later
- [ ] Xcode Command Line Tools (for compilation)

### Step 1: Install Xcode Command Line Tools
```bash
xcode-select --install
```

### Step 2: Install Python 3.11

#### Option A: Using Homebrew (Recommended)
```bash
# Install Homebrew if not already installed
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install Python 3.11
brew install python@3.11

# Verify installation
python3.11 --version
```

#### Option B: Using pyenv (For Multiple Python Versions)
```bash
# Install pyenv
brew install pyenv

# Add to shell profile (~/.zshrc or ~/.bash_profile)
echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.zshrc
echo 'command -v pyenv >/dev/null || export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.zshrc
echo 'eval "$(pyenv init -)"' >> ~/.zshrc

# Reload shell
source ~/.zshrc

# Install Python 3.11
pyenv install 3.11.7
pyenv global 3.11.7
```

#### Option C: Official Python Installer
- [ ] Download Python 3.11 from [python.org](https://www.python.org/downloads/)
- [ ] Run the installer package
- [ ] Ensure "Add Python to PATH" is checked during installation

### Step 3: Install Cursor IDE
```bash
# Using Homebrew
brew install --cask cursor

# Or download from https://cursor.sh/
```

### Step 4: Verify Python Installation
```bash
python3.11 --version
pip3.11 --version
```

---

## Post-Installation Steps

### Step 1: Upgrade pip
```bash
python3.11 -m pip install --upgrade pip
```

### Step 2: Install Essential Development Tools
```bash
# Install pytest, jupyter, and other common tools
pip install pytest jupyter notebook jupyterlab ipykernel black flake8 mypy

# Verify installations
pytest --version
jupyter --version
```

### Step 3: Configure Cursor IDE

#### Python Interpreter Setup
- [ ] Open Cursor IDE
- [ ] Press `Cmd+Shift+P`
- [ ] Type "Python: Select Interpreter"
- [ ] Choose your Python 3.11 installation

#### Recommended Extensions
- [ ] Python (Microsoft)
- [ ] Pylance (Microsoft)
- [ ] Jupyter (Microsoft)
- [ ] Python Test Explorer
- [ ] Black Formatter
- [ ] Flake8

### Step 4: Create and Configure Virtual Environment
```bash
# Create project directory
mkdir my-python-project
cd my-python-project

# Create virtual environment
python3.11 -m venv venv

# Activate virtual environment
source venv/bin/activate

# Upgrade pip in virtual environment
pip install --upgrade pip

# Install project dependencies
pip install pytest jupyter notebook
```

### Step 5: Create requirements.txt
```bash
# Generate requirements file
pip freeze > requirements.txt

# Or create manually with essential packages
echo "pytest>=7.0.0
jupyter>=1.0.0
notebook>=6.0.0
ipykernel>=6.0.0" > requirements.txt
```

---

## Verification Checklist

### Python Installation
- [ ] `python3.11 --version` shows Python 3.11.x
- [ ] `pip3.11 --version` shows pip version
- [ ] Python can import standard libraries (math, os, sys)

### Virtual Environment
- [ ] Can create virtual environment: `python3.11 -m venv test_env`
- [ ] Can activate virtual environment
- [ ] Can install packages in virtual environment
- [ ] Can deactivate virtual environment

### Development Tools
- [ ] `pytest --version` works
- [ ] `jupyter --version` works
- [ ] `jupyter notebook` starts successfully
- [ ] `jupyter lab` starts successfully

### Cursor IDE
- [ ] Cursor opens without errors
- [ ] Python interpreter is correctly selected
- [ ] Can create and run Python files
- [ ] IntelliSense/autocomplete works
- [ ] Can run pytest from within Cursor
- [ ] Can open Jupyter notebooks in Cursor

### Test Setup
```python
# Create test_example.py
def test_basic():
    assert 1 + 1 == 2

# Run with pytest
pytest test_example.py
```

### Jupyter Test
```python
# Create a simple notebook cell
import sys
print(f"Python version: {sys.version}")
print("Jupyter is working!")
```

---

## Troubleshooting

### Common Issues

#### Python Not Found
- Ensure Python is in PATH: `echo $PATH`
- Verify installation: `which python3.11`

#### pip Not Working
```bash
# Reinstall pip
python3.11 -m ensurepip --upgrade
# or
curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py
python3.11 get-pip.py
```

#### Virtual Environment Issues
```bash
# Recreate virtual environment
rm -rf venv
python3.11 -m venv venv
source venv/bin/activate
```

#### Cursor IDE Issues
- [ ] Restart Cursor after Python installation
- [ ] Check Python interpreter selection
- [ ] Verify extensions are installed and enabled
- [ ] Check Cursor logs for errors

#### Jupyter Issues
```bash
# Reinstall Jupyter
pip uninstall jupyter notebook jupyterlab
pip install jupyter notebook jupyterlab

# Reset Jupyter configuration
jupyter --config-dir
# Remove or rename the config directory if needed
```

### macOS-Specific Issues

- **Xcode Command Line Tools**: Install if compilation fails
- **Homebrew**: Update with `brew update && brew upgrade`
- **Permission Issues**: Use `sudo` only when necessary
- **PATH Issues**: Ensure Python is in your shell's PATH
- **Architecture Issues**: Use Rosetta 2 if needed for Intel-based packages on Apple Silicon

---

## Quick Reference Commands

### Virtual Environment Management
```bash
# Create
python3.11 -m venv myenv

# Activate
source myenv/bin/activate

# Deactivate
deactivate

# Remove
rm -rf myenv
```

### Package Management
```bash
# Install package
pip install package_name

# Install from requirements
pip install -r requirements.txt

# Generate requirements
pip freeze > requirements.txt

# Upgrade package
pip install --upgrade package_name
```

### Testing
```bash
# Run all tests
pytest

# Run specific test file
pytest test_file.py

# Run with verbose output
pytest -v

# Run with coverage
pytest --cov=my_module
```

### Jupyter
```bash
# Start Jupyter Notebook
jupyter notebook

# Start JupyterLab
jupyter lab

# List kernels
jupyter kernelspec list

# Install kernel for virtual environment
python -m ipykernel install --user --name=myenv --display-name="Python (myenv)"
```

---

## Next Steps

After completing this setup:

1. [ ] Create your first Python project
2. [ ] Set up version control with Git
3. [ ] Configure your development workflow
4. [ ] Explore Cursor IDE features and extensions
5. [ ] Set up continuous integration (optional)

For additional help, refer to:
- [Python Official Documentation](https://docs.python.org/3.11/)
- [Cursor IDE Documentation](https://cursor.sh/docs)
- [pytest Documentation](https://docs.pytest.org/)
- [Jupyter Documentation](https://jupyter.org/documentation)

# PAI Assignment 1
## Part (a): Virtual Environment Setup

### Commands Used

1. Install uv:
   curl -LsSf https://astral.sh/uv/install.sh | sh

2. Add uv to PATH:
   source $HOME/.local/bin/env

3. Create project folder:
   mkdir pai-a1 && cd pai-a1

4. Create virtual environment:
   uv venv

5. Activate virtual environment:
   source .venv/bin/activate

### Why is a virtual environment needed?

A virtual environment isolates project dependencies from other Python projects.
It helps manage library versions and avoids dependency conflicts between projects.

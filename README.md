# Check uv installation
uv --version

# Check if uv is in PATH
python -c "import shutil; print(shutil.which('uv'))"

# Install uv if not available
pip install uv

# Create new project
uv init AI_Travel_Planner
cd AI_Travel_Planner

# Check available Python versions
uv python list

# Install specific Python version
uv python install cpython-3.10.18-windows-x86_64-none

# Deactivate conda if active
conda deactivate

# Create virtual environment
uv venv env --python cpython-3.10.18-windows-x86_64-none

# Activate virtual environment
env\Scripts\activate.bat

# Add dependencies
uv add pandas streamlit fastapi uvicorn

# Check installed packages
uv pip list

# Run Streamlit app
streamlit run streamlit_app.py

# Run FastAPI app
uvicorn main:app --reload --port 8000

## Setup & Installation

Follow these steps to set up the project on your machine:

1. Install uv
   Choose the command for your operating system: [1]

# macOS/Linux

```bash
curl -LsSf https://astral.sh | sh
```

# Windows (PowerShell)

```bash
powershell -c "irm https://astral.sh | iex"
```

# Alternative (via pip if you already have Python)

```bash
pip install uv
```

2. Clone and Setup the Project
   Run the following commands in your terminal:

```bash
# Clone the repository
git clone https://github.com/Mwale-Jonathan/csc4792-data-mining.git
cd csc4792-data-mining
# Create a virtual environment and install all dependencies
uv sync
```

3. Activate the Environment

```bash
# macOS/Linux
source .venv/bin/activate
# Windows
.venv\Scripts\activate
```

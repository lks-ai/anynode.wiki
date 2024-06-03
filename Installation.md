# Installation

Installing AnyNode is easy and can be done in a few ways. Follow these steps to get started:

### Prerequisites
Ensure you have:
- Python 3.8+
- [ComfyUI](https://github.com/comfyanonymous/ComfyUI) installed and running

### Installation Methods

#### 1. **ComfyUI Manager**
1. Open ComfyUI Manager.
2. Search for "AnyNode".
3. Click Install.

#### 2. **Manual Installation**
- **Linux/Mac OS/Windows**:
  1. Clone the repository:
     ```bash
     git clone https://github.com/lks-ai/anynode.git
     cd anynode
     ```
  2. Install dependencies:
     ```bash
     pip install -r requirements.txt
     ```
  3. Set environment variables for APIs:
     ```bash
     export OPENAI_API_KEY='your_openai_api_key'
     export GOOGLE_API_KEY='your_google_api_key'
     ```
  4. Integrate with ComfyUI:
     ```bash
     cp -r anynode /path/to/ComfyUI/custom_nodes/
     ```
  5. Restart ComfyUI and load AnyNode.

### Setting Environment Variables

#### Windows
1. Open **System Properties**.
2. Click **Environment Variables**.
3. Under **User Variables** or **System Variables**, click **New**.
4. Add `OPENAI_API_KEY` and `GOOGLE_API_KEY` with your keys.

#### Linux (Bash)
1. Open your terminal.
2. Edit `.bashrc`:
   ```bash
   nano ~/.bashrc
   ```
3. Add the following lines at the end:
   ```bash
   export OPENAI_API_KEY='your_openai_api_key'
   export GOOGLE_API_KEY='your_google_api_key'
   ```
4. Save and exit (`CTRL+O`, `CTRL+X`).
5. Reload `.bashrc`:
   ```bash
   source ~/.bashrc
   ```

### Troubleshooting & Common Pitfalls

- **Dependencies**: Ensure all required Python packages are installed.
- **API Keys**: Verify your API keys are correctly set in the environment variables.
- **Virtual Environment**: If you’re using a virtual environment, make sure to set environment variables within that environment.
- **ComfyUI Integration**: Ensure AnyNode is correctly placed in the `ComfyUI/custom_nodes` directory.
- **Restarting**: Always restart ComfyUI after making changes.

#### Easy Fixes for Common Mistakes
Here is a growing list of common mistakes that users have had which are understandable and easy to fix. Each fix is linked to the issue with the problem and resolution clearly defined.
- [Formatting for the `server` input on AnyNode Local LLM](https://github.com/lks-ai/anynode/issues/14)


For detailed instructions and troubleshooting, refer to the [README](https://github.com/lks-ai/anynode).
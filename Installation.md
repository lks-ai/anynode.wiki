# Installation

Installing AnyNode is easy and can be done in a few ways:

### Prerequisites
Ensure you have:
- Python 3.8+
- [ComfyUI](https://github.com/comfyanonymous/ComfyUI) installed and running

### Installation Methods

#### 1. **ComfyUI Manager**
- Search for "AnyNode" in ComfyUI Manager and install it directly.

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

### Troubleshooting & Common Pitfalls
- **Dependencies**: Ensure all required Python packages are installed.
- **API Keys**: Verify your API keys are correctly set in the environment variables.
- **ComfyUI Integration**: Ensure AnyNode is correctly placed in the `ComfyUI/custom_nodes` directory.

For detailed instructions and troubleshooting, refer to the [README](https://github.com/lks-ai/anynode).
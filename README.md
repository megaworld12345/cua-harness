# Cua-harness

This project is a complete, modular desktop application built in pure Python using `PyQt6`, inspired by the architecture and clean aesthetic of DeepSeek Harness. It integrates local LLM inference, multimodal vision, and an autonomous Computer Use Agent.

## 🌟 Features

*   **Local LLM Chat:** Chat with local `.gguf` models using `llama-cpp-python` with smooth token streaming.
*   **Multimodal Vision:** Ask questions about what is currently on your screen using the "Ask About Screen" feature.
*   **Autonomous Agent:** Toggle an **Autopilot Mode** that uses a structured ReAct loop to perform desktop tasks (e.g., opening applications, typing, clicking) based on a user-defined goal.
*   **Modular Design:** The application is split into dedicated modules for UI, LLM, Agent, and model management.

## 🛠️ Tech Stack

*   **UI:** `PyQt6` (Dark Theme)
*   **LLM/VLM:** `llama-cpp-python` (Supports CUDA, Vulkan, CPU)
*   **Screen/Input:** `mss`, `pyautogui`, `pyperclip`
*   **Model Management:** `huggingface-hub`

## ⚙️ Setup and Installation

1.  **Clone the Repository:**
    ```bash
    git clone <https://github.com/megaworld12345/cua-harness>
    gh repo clone megaworld12345/cua-harness
    ```

2.  **Install Dependencies:**
    ```bash
    pip install -r requirements.txt
    ```
    **⚠️ IMPORTANT: Installing `llama-cpp-python`**
    You must install `llama-cpp-python` with the correct hardware acceleration flags for performance. Check the official documentation for the latest flags, but here are common examples:
    *   **For CUDA (NVIDIA):**
        ```bash
        pip install llama-cpp-python --force-reinstall --no-cache-dir --verbose --extra-index-url https://abetlen.github.io/llama-cpp-python/wheels/cu121
        ```
    *   **For Vulkan:**
        ```bash
        pip install llama-cpp-python --force-reinstall --no-cache-dir --verbose --extra-index-url https://abetlen.github.io/llama-cpp-python/wheels/vulkan
        ```
    *   **For CPU only:**
        ```bash
        pip install llama-cpp-python
        ```

3.  **Run the Application:**
    ```bash
    python main.py
    ```

## 🧠 Agent Workflow

The Computer Use Agent operates via a continuous ReAct loop:
1.  **Capture:** Takes a screenshot of the current desktop.
2.  **Prompt:** Sends the screenshot and task history to the VLM.
3.  **Decide:** The VLM outputs a strict JSON action (e.g., `{"action": "move_and_click", "details": {"x": 450, "y": 320}}`).
4.  **Act:** The agent executes the action using smooth, human-like cursor movements.
5.  **Repeat:** Continues until the `done` action is emitted.

## 📄 Documentation

For detailed guides, please see the [docs/](docs/) folder.

## 🤖 AI System Documentation

This project is designed to be easily forkable by other AI systems. See the `AGENTS.md` and `CLAUDE.md` files for detailed architectural blueprints.

# Agent Architecture Blueprint

This document details the design and implementation of the autonomous agents within the DeepSeek Harness Python application.

## 🤖 Computer Use Agent (The Autopilot)

The primary agent is the `ComputerAgentWorker`, which implements a sophisticated ReAct (Reasoning and Acting) loop.

### 🧠 Core Loop
The agent operates in a continuous cycle:
1.  **Observation:** Captures the current screen state using `mss`.
2.  **Reasoning:** Sends the observation and task history to the LLM (`LLMEngineWorker`). The LLM is strictly prompted to output a JSON object containing a `thought` and a structured `action`.
3.  **Action:** Executes the action using `pyautogui` primitives.
4.  **Reporting:** Sends the step details (thought, action, screenshot) back to the UI for visualization.

### 🛠️ Toolset (Actions)
The agent is equipped with a defined set of tools, all mapped to specific JSON actions:
*   `move_and_click`: Moves the cursor smoothly (`duration=0.45`) and performs a click.
*   `type_text`: Inputs text using `pyautogui.write()`.
*   `hotkey`: Executes system shortcuts (e.g., `win+r`).
*   `scroll`: Scrolls the current window.
*   `wait`: Pauses execution for a specified duration.
*   `done`: Signals the successful completion of the task.

### 🛡️ Safety and Control
*   **Failsafe:** `pyautogui.FAILSAFE = True` is enabled, allowing the user to immediately abort the agent by moving the mouse to the top-left corner.
*   **Kill Switch:** A global hotkey (or UI button) is implemented to halt the agent loop gracefully.
*   **Visualization:** A persistent HUD pill provides real-time status and a visible stop button.

## 💡 Design Principles
*   **Concurrency:** All agent and LLM operations run in dedicated `QThread` workers to maintain a responsive GUI.
*   **Modularity:** The agent logic is completely decoupled from the UI, allowing for easy swapping of the LLM backend (e.g., from GGUF to Claude API).
*   **Structured Output:** Strict JSON enforcement is used to ensure the LLM's output is reliably parsable by the agent's execution logic.
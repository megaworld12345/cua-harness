# Support and Troubleshooting Guide

This document provides common troubleshooting steps and support information for the DeepSeek Harness Python Desktop Application.

## 🛑 Common Issues

### 1. `llama-cpp-python` Installation Errors
**Symptom:** `ImportError: No module named 'llama_cpp'` or compilation failures.
**Cause:** Incorrect installation flags for your hardware (CUDA/Vulkan/CPU).
**Solution:** Re-run the installation command from the `README.md`, ensuring you match the flags to your system's setup.

### 2. Agent Fails to Act
**Symptom:** The agent loop runs but never performs an action, or it gets stuck in a loop.
**Cause:** The LLM is not generating valid JSON, or the action coordinates are out of bounds.
**Solution:**
*   Check the console for LLM errors.
*   If the LLM is generating text instead of JSON, adjust the system prompt in `llm_engine.py` to be stricter about the JSON format.
*   Ensure the model is correctly loaded and has sufficient context (`n_ctx`).

### 3. UI Freezes
**Symptom:** The application becomes unresponsive during LLM calls or agent activity.
**Cause:** Blocking operations are running on the main GUI thread.
**Solution:** This should not happen with the current architecture, as all heavy lifting is delegated to `QThread` workers. If it does, check for synchronous calls in `main.py` or `ui_components.py`.

## 🆘 Contact Support
If the issue persists, please provide the following information:
1.  Your operating system and version.
2.  The exact error message from the console.
3.  The relevant log output from the application.
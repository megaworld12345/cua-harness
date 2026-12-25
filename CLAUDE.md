# Claude AI Integration Blueprint

This document outlines the architectural considerations for integrating Claude models into the DeepSeek Harness Python application.

## 🧠 Model Compatibility
Claude models, particularly those supporting multimodal input, require specific API wrappers. The current `llama-cpp-python` engine is optimized for GGUF models. To integrate Claude, a separate API client (e.g., Anthropic's official Python SDK) would need to be implemented.

## 🔄 Integration Strategy
1.  **New Worker Thread:** A `ClaudeWorker` thread would be created, parallel to `LLMEngineWorker`.
2.  **API Handling:** This worker would handle API calls, managing rate limits and authentication.
3.  **Input/Output:** The `ClaudeWorker` would use the same `pyqtSignal` mechanism (`token_streamed`, `task_completed`) to communicate results back to the `MainWindow` and `ApplicationController`.
4.  **Agent Loop Modification:** The `ComputerAgentWorker` would be modified to check a configuration flag (`llm_provider: 'claude'`) and route the action generation request to the `ClaudeWorker` instead of the `LLMEngineWorker`.

## 💡 Key Considerations
*   **Cost:** Claude API usage introduces operational costs, unlike local GGUF inference.
*   **Latency:** Network latency will be higher than local inference.
*   **Tool Use:** Claude's function calling capabilities would need to be mapped to the existing structured JSON action schema (`move_and_click`, `type_text`, etc.).
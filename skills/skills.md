# Skills Catalog

This directory contains definitions for reusable skills that can be invoked by the application or other AI systems.

## 🖥️ computer-use
**Description:** Provides the core functionality for desktop automation. This skill must be loaded before any Computer Use Agent (CUA) tool call.
**Usage:** Defines rules for minimizing disruption, handling failures, obtaining user approval, and protecting privacy during desktop interaction.
**Dependencies:** Requires a loaded VLM model and the `ComputerAgentWorker` to be active.

## 🩺 diagnose-windows-sandbox-acl
**Description:** A diagnostic tool for Windows environments. Use this when DSH sandbox access is unexpectedly denied (e.g., file writes fail, path reads fail).
**Usage:** Runs a bundled command to inspect the path and repair any detected ACL problems in a single run.
**Scope:** Windows only.

## 📚 dsh-doc
**Description:** Provides factual information about the DeepSeek Harness (DSH) runtime itself.
**Usage:** Use when designing, reviewing, or debugging DSH plugins, bundles, or tool definitions. It grants no file modification permissions.

## ⏫ dsh-upgrade-plugin
**Description:** A utility for managing DSH plugins after a runtime upgrade.
**Usage:** Used to find, fix, re-enable, or check compatibility of profile plugins against the running DSH version.

## 🔬 inspector-trace
**Description:** A performance analysis tool for local DSH Inspector CPU captures.
**Usage:** Used for investigating Host stalls, flame charts, or trace-backed performance issues.

## 📄 office
**Description:** A comprehensive tool for handling Microsoft Office documents.
**Usage:** Used to create, read, edit, validate, convert, or recalculate Word, PowerPoint, and Excel files. Requires loading first.
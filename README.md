# research-nexus

A comprehensive framework for orchestrating, testing, and validating sophisticated research agents and data pipelines through flexible parsers and evaluation metrics.

## Overview

`research-nexus` is designed to be a robust and flexible environment for managing complex research workflows involving data processing, agent coordination, and rigorous quality assurance. It provides the core infrastructure necessary to define research agents, manage data input and output, execute complex analytical protocols (such as motion tracking, EEG analysis, and image comparisons), and validate the results rigorously using sophisticated evaluation metrics.

By integrating flexible parsers and structured evaluation logic, the framework facilitates end-to-end management of highly complex, multi-step research operations.

## Features

*   **Agent Orchestration:** Tools for defining, managing, and coordinating sophisticated research agents across pipelines.
*   **Flexible Data Parsing:** Supports modular parsers and sinks for various data types (e.g., JSONL files, document properties) enabling deep data extraction and preparation.
*   **Advanced Analytical Modules:** Integrates specialized modules for domain-specific analyses, including EEG signal handling, motion protocol processing, and image comparison metrics.
*   **Structured Validation:** Implements comprehensive testing procedures for reasoning nodes, performance baselines, and evaluation results, ensuring the accuracy and reliability of agent outputs.
*   **Framework-Driven Structure:** Utilizes Pydantic schemas for strict data validation and utilizes custom utilities for flexible feature extraction and path handling.
*   **Evaluation Configuration:** Supports parameterized evaluation strategies via separate configuration files for prompt injection, application context, and agent settings.

## Setup

This framework requires Python environment setup to utilize the research agent, data pipeline, and testing capabilities.

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/brzdev69/research-nexus.git
    cd research-nexus
    ```

2.  **Install Dependencies:**
    Install necessary dependencies using the setup scripts to initialize the environment.
    ```bash
    # Setup environment and dependencies
    python cli_setup.py install
    ```

3.  **Run Build and Test Commands:**
    Execute the primary build or testing commands defined in the repository to set up, configure, and validate the system.
    ```bash
    python build.py
    # Run comprehensive tests and regression checks
    python -m unittest discover tests
    ```

## Architecture Notes

The framework is structured around modular data processing and agency coordination within the `src/` directory:

*   **Agent and Coordination Layer:** Handles the orchestration (`agent_orchestration.py`, `coordinator.py`, `sandbox_executor.py`) for running tasks and agents.
*   **Data Processing & Parsing:** Modules focused on ingestion and preparation, utilizing flexible parsers and sinks (e.g., `data/parsers_overview.py`, `data/jsonl_file_sink.py`).
*   **Utility Layer:** Essential utilities (`utils/tree_interpreter.py`, `utils/image_manager.py`, `utils/weights_converter.py`) provide common functions for data manipulation and file handling.
*   **Domain-Specific Analysis:** Dedicated modules handle specialized research tasks (e.g., `eeg_analysis.py`, `motion_protocol.py`, `data/image_comparison_metrics.py`).
*   **Validation and Logic:** Includes core exception handling, reasoning structure, and sophisticated testing routines to ensure data integrity and agent reliability.
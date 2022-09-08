# schema-grid

A comprehensive suite for building tested, responsive dashboards utilizing advanced schema validation and module resolution logic.

---

## Description

`schema-grid` is a robust framework designed to manage the complexity of data visualization and application structuring. It provides advanced capabilities for defining, validating, and executing dynamic data pipelines. By integrating sophisticated schema validation and module resolution techniques, `schema-grid` ensures that data flows correctly, modules interact reliably, and visualization outputs are consistent, tested, and highly responsive.

This repository contains a suite of utility modules, core module resolution logic, data stream handlers, feature-specific test cases, and build scripts necessary to deploy and manage enterprise-level dashboards based on strict data contracts.

## Features

*   **Advanced Schema Validation:** Strict validation of data inputs and output against defined schemas using system-level configuration (`rules_manifest.toml`, `zero_native.toml`).
*   **Module Resolution Logic:** Dynamic and structured resolution for dependencies and shared features to ensure predictable system behavior (`src/core/module_resolution.js`).
*   **Responsive Dashboard Utilities:** Handlers for calculating and shaping responsive data displays (`src/utils/field_responsive.js`, `src/utils/shader_demo.js`).
*   **Extensive Testing Suite:** Comprehensive test coverage for module functionality, data logic, and system interactions across various layers (tests for memory, budget evaluation, network streams, and core features).
*   **Data Flow Management:** Handles asynchronous data fetching tasks and stream exports necessary for live dashboard data (`src/network/fetch_tasks.js`, `src/network/stream_exports.js`).
*   **Visualization Ready:** Includes modules, such as D3 Sankey implementations, preparatory to creating complex, interconnected data visualizations.

## Setup and Installation

### Prerequisites

*   Node.js (LTS recommended)

### Installation

1.  Clone the repository:
    ```bash
    git clone https://github.com/kjabal1231/schema-grid.git
    cd schema-grid
    ```

2.  Install project dependencies:
    ```bash
    npm install
    ```

### Running Tests

The suite includes numerous validation and functional tests. Execute the following command to run all tests:

```bash
npm test
```

### Execution Scripts

The provided build scripts facilitate specific operational tasks:

*   **Build Release (Standalone):**
    ```bash
    npm run build-standalone-code
    ```
*   **Script Execution (General Logic):**
    ```bash
    node script
    ```

## Structure Guide

The project is structured into logical layers, separated into core functions, data utilities, networking services, configuration manifest files, and a robust testing directory:

*   **`src/`**: Contains the core application logic, module definitions, validation rules, and utility functions for visualization and system operations.
    *   `src/core/`: Core management logic, including module resolution.
    *   `src/network/`: Handlers for external data fetching and stream exports.
    *   `src/visualization/`: Modules dedicated to creating data charts (e.g., D3 Sankey).
    *   `src/utils/`: General purpose helpers for responsiveness, modality, and design shaders.
*   **`tests/`**: Holds all end-to-end, functional, and property-based tests ensuring system integrity and correctness.
*   **Manifest & Configuration**: Configuration files defining the structure and validation standards.

## API Endpoints and Files Reference

The repository utilizes multiple manifest files and code snippets to define its operational specifications:

*   **`rules_manifest.toml`**: Specifies the governing data contract rules for the system.
*   **`zero_native.toml`**: Defines underlying data structure properties and validation settings.
*   **`code_snippet.js` / `code_example.js`**: Demonstrate specific functionalities in an isolated manner.
*   **`server_setup.js`**: Configuration for setting up the core server environment.
*   **`schedule_tasks.js` / `build_script.js`**: Scripts automating code building and operation management.

By adhering to the defined schemas and utilizing the provided module resolution paths, developers can build highly efficient and responsive data-driven dashboards through the `schema-grid` framework.
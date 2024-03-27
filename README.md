# agent-cascade

**An orchestration framework for managing state, executing agents, and ensuring full system lifecycle testing and telemetry.**

`agent-cascade` is a robust framework designed to manage complex agent workflows by providing comprehensive state management, agent execution capabilities, and rigorous system testing infrastructure. It acts as an orchestration layer, allowing users to define, execute, monitor, and validate the entire lifecycle of multi-agent systems, ensuring reliability and complete telemetry tracking throughout the process.

## 🚀 Features

*   **Agent Execution Management:** Facilitates the execution of specific agents and managing their flow within a defined cascade sequence.
*   **State Management:** Provides utilities for tracking, updating, and managing the state across complex agent workflows.
*   **Lifecycle Testing & Telemetry:** Integrates comprehensive testing procedures and telemetry mechanisms to verify the stability and outcome of system executions (e.g., `system_lifecycle_golden_tests.ts`).
*   **System Design Framework:** Supports structuring the overall system design and defining necessary schemas for complex interactions (`system_design.ts`, `finding_schema.ts`).
*   **Extensive Utility Functions:** Includes tools for various operations, such as data extraction, directory writing, file operations, server broadcasting, and custom input/output presentation.
*   **UI/Interaction Components:** Provides components for user interaction and display, including drag views, chat prompts, and context menus, enabling interactive system oversight.
*   **Modularity:** Designed with modular components suitable for scaling complex agent interactions.

## ✨ Architecture Highlights

The framework is structured around handling the core aspects of agent orchestration:

*   **Agent Workflow:** Execution flows are managed sequentially or branch into agent-specific tasks (e.g., `$agent_run.ts`, `agent_example.ts`).
*   **State Persistence:** Reliable state tracking is handled by specialized utilities (e.g., `state_utils.ts`, `delta_system.ts`).
*   **Validation Layer:** Built-in mechanisms ensure that lifecycle testing and golden telemetry tests are performed after each stage of operation.
*   **Data Handling:** Tools are available for internal data processing and export (`data_extractor.ts`, `zip_builder.ts`).

## ⚙️ Installation

The repository consists entirely of TypeScript and related configuration files, providing the framework code itself.

To run this project, you typically need a Node.js environment.

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/jshu2918/agent-cascade.git
    cd agent-cascade
    ```

2.  **Install dependencies:**
    Depending on the implementation scope, necessary dependencies (e.g., framework libraries, specific runtime) should be installed.

3.  **Execution:** Source files (like `src/*.ts`) can be compiled and run via standard Node.js execution or configured for a build setup.

## 🔑 Usage

The framework enables developers to define how agents interact, how the system moves through different states, and how testing and telemetry are mandated across the flow.

### Core Flow
A typical operation within `agent-cascade` involves defining the system state, initiating agent execution, capturing telemetry, and validating the results.

1.  **Setup System:** Define the initial constraints and architecture (`src/system_design.ts`).
2.  **Manage State:** Initialize and track the current system state using state utilities (`src/state_utils.ts`).
3.  **Execute Agent:** Trigger a specific agent workflow (e.g., `./src/agent_run.ts`).
4.  **Capture Telemetry:** Integrate telemetry capture hooks throughout the execution to log metrics and events.
5.  **Verify Lifecycle:** Execute golden tests to confirm the system stability after the agent execution (`src/system_lifecycle_golden_tests.ts`).

### Example Utility Integration

This framework integrates diverse operational utilities:

*   **Data I/O:** Manage exported data and storage (`src/directory_writer.ts`, `src/zip_builder.ts`).
*   **Messaging:** Facilitate communication or display views through custom interfaces (`src/panel_chat_base_prompt.ts`, `src/channel_section.tsx`).
*   **Processing:** Handle specialized data tasks (e.g., `src/data_extractor.ts`).
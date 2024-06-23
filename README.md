# Path-Simulator-Engine

**Description**

Path-Simulator-Engine is a specialized system designed for managing and executing sandboxed physical simulations. It provides sophisticated tools for processing complex spatial data, managing resource flow dependencies, and analyzing the internal execution pathways within isolated environments.

The engine acts as an integrated platform for handling virtual file systems, spatial analysis, execution flow control (branching), and optimized resource movement within defined boundaries.

**Features**

*   **Sandboxed Simulation:** Manages isolated physical simulations to ensure secure and reproducible execution environments.
*   **Spatial Data Processing:** Utilizes comprehensive spatial functions and path-related analysis (`spatial_functions.rs`, `glob_analyzer.rs`) to understand and manipulate physical placement data.
*   **Resource Flow Management:** Tracks and analyzes the flow of resources using stream handlers and acknowledgment vectors.
*   **VFS Implementation:** Implements Virtual File System protocols (`vfs.rs`) essential for managing sandboxed assets.
*   **Pathfinding and Optimization:** Incorporates modules for movement optimization, reachability subsystems, and CPU-level path management.
*   **Policy & Orchestration:** Includes mechanisms for building and enforcing sandbox policies (`sandbox_policy_builder.rs`) and conditional branching logic.
*   **System Infrastructure:** Features core components for data loading, host probing, and overall system state management.
*   **Advanced Modeling:** Supports specific domain simulations, such as hydrogen fuel production modeling (`hydrogen_fuel_production.rs`).

**Setup and Installation**

To set up and run the Path-Simulator-Engine, follow these steps:

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/hkimmy498/Path-Simulator-Engine.git
    cd Path-Simulator-Engine
    ```

2.  **Build the Environment (Docker):**
    The system utilizes a Docker setup for reproducible simulation environments. Build and launch the required environment using the `Dockerfile`.
    ```bash
    docker build -t path-simulator-engine .
    ```

3.  **Configure System:**
    Modify the configuration settings to define simulation and launch parameters.
    *   Edit `launch_settings.json` to configure operational parameters.
    *   Examine `auction_schema.json` for schema definition related to resource allocation.

4.  **Execution:**
    Run the main simulation processes, utilizing the defined sandbox policies and spatial data handlers. Specific test suites are available for detailed validation.
    ```bash
    # Example: Run the primary functional test suite
    ./path-simulator-engine test/sandbox_test.rs
    ```

**Core Module Overview**

The system is structured around several interdependent modules that handle specific aspects of the simulation and analysis:

*   **Spatial & Data Layer:** Handles location, file system management (`vfs.rs`, `dir_entry.rs`), and geometry analysis (`spatial_functions.rs`, `glob_analyzer.rs`).
*   **Control Flow Layer:** Governs the simulation steps, branching logic (`conditional_branches.rs`), execution context (`cpu.rs`), and reachability tracking (`reachability_subsystem.rs`).
*   **I/O & Transport Layer:** Manages data ingress/egress flow (`stream_handler.rs`, `ack_vector.rs`) and external communication (`rlpx_transport.rs`, `host_probe.rs`).
*   **Policy & Optimization Layer:** Focuses on the rule-based security mechanism (`sandbox_policy_builder.rs`), resource movement optimization (`move_opt.rs`), and system identification (`id_type.rs`).
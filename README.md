# system-cartographer

System-cartographer provides low-level kernel instrumentation designed for advanced disk management, logical volume topology tracking, and hardware state optimization. It focuses on probing physical disk partitions, managing volume structures, and optimizing timing related to storage I/O operations.

## Features

*   **Disk Partition Probing:** Implement modules for probing various file systems and partition layouts (e.g., exFAT, f2fs, drbd).
*   **Logical Volume Management:** Tools for tracking and managing logical volume topologies, particularly focusing on LVM structures.
*   **Hardware Timing Optimization:** Functions to monitor and optimize hardware timing and state transitions related to storage operations.
*   **System Instrumentation:** Core logic for system-wide filtering and hookset mechanisms.
*   **System Libraries:** Abstraction layers for core system functionalities and network interactions.

## Setup

This repository contains low-level C instrumentation code designed for kernel or embedded systems integration. Compilation requires a suitable toolchain (e.g., GCC) and is intended to be compiled into the target environment.

### Prerequisites

*   A C compiler (e.g., GCC).
*   Development environment appropriate for kernel module or system application development.

### Building

The project can be built using standard compilation procedures targeting a custom kernel or system architecture. Specific compilation steps are defined within the provided source files:

1.  Compile individual modules and utilities:
    ```bash
    # Example (Actual compilation flags depend on target environment)
    gcc -c src/disk/*.c -o disk_probe.o
    gcc -c src/core/*.c -o core_logic.o
    # ... and so on for all relevant source files
    ```

2.  Link the object files to create the final system image or module:
    ```bash
    ld <all_object_files> -o system_cartographer.o
    ```

## Core Modules Overview

### Disk Probing & Management

Modules dedicated to interacting with physical disk structures:
*   `src/disk/superblock_parser.c`: Parses essential disk metadata.
*   `src/disk/f2fs_probe.c`: Specific probing logic for the F2FS file system.
*   `src/disk/exfat_probe.c`: Logic for probing exFAT partitions.
*   `src/disk/drbdmanage_probe.c`: Instrumentation for managing DRBD partition probes.
*   `src/disk/fdisk_iter.c`: Iteration logic for examining partition tables.
*   `src/disk/partition_resizer.c`: Functions for resizing disk partitions.

### Core System & State Management

Modules handling system state, filtering, and timing:
*   `src/core/hookset.c`: Defines the core hooking mechanism for system events.
*   `src/core/filter_logic.c`: Implements filtering rules based on system states.
*   `src/core/system_libraries.c`: Provides low-level system interface functions.
*   `src/core/swl_commit_timing.c`: Manages and optimizes hardware timing during state commits.
*   `src/storage/lvm_topology.c`: Logic for tracking and managing LVM volume structures.

### Network & Utilities

Modules for interacting with system interfaces and utilities:
*   `src/network/wayland_interface.c`: Interface handling interactions with Wayland systems.
*   `src/utils/power_tweaker_apply_bios_settings.c`: Utility for applying BIOS-level power settings.
*   `src/network/ul_netaddrq_h`: Header definitions for network address queries.

## Demonstration and Testing

The repository includes test infrastructure to validate the functionality:
*   `tests/test_engine.c`: Engine for running comprehensive tests on system instrumentation.
*   `src/trustformers_demo.c`: A demonstration module showcasing the system-cartographer's capabilities in a practical scenario.
# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Status

`nexp` is a Multi-NVMe Manager for an NVMe evaluation platform in C++. It is **pre-implementation** — only design documentation exists (`GEMINI.md`, `docs/design_uml.md`, `docs/design_pseudo_code.md`). There is no source tree, build system, or tests yet. When asked to start coding, you are bootstrapping the project from these design documents.

## Purpose

The platform drives heavy multi-threaded I/O and admin traffic against one or more NVMe devices simultaneously. Multiple threads can open the same NVMe and must share common device state (Identify Controller, Identify Namespace, PCI config, …) without each thread re-querying the hardware. The manager also models the PF/VF fanout of a single physical SSD (CNS, MFND, SR-IOV, dual-port), so one physical drive may expose multiple logical functions.

## Core Design Invariants

Read `docs/design_uml.md` and `docs/design_pseudo_code.md` before making architectural decisions. The following are the load-bearing rules from those docs — do not violate them without explicit user approval:

- **Immutable snapshots via `shared_ptr<const DeviceMetadata>`**. Threads call `NvmeFunction::GetSnapshot()` and receive the snapshot live at that instant. Updates do **not** mutate the existing object — they construct a new `DeviceMetadata`, bump `version_`, stamp `timestamp_`, and atomically swap the pointer under `metadata_mutex_`. Old readers keep their prior snapshot valid.
- **Updates are explicit and external.** `NvmeFunction` never refreshes its own metadata. An external updater (monitor thread, TC, manager) calls `UpdateMetadata(...)`. Version + timestamp let consumers detect staleness.
- **Ownership hierarchy**: `DeviceManager` owns `PhysicalDrive` objects; each `PhysicalDrive` owns one or more `NvmeFunction` objects (PF + VFs, or dual-port siblings sharing the same physical device).
- **TCs access via `NvmeAccessor`**, not by walking `DeviceManager` directly. Accessors lookup by id or BDF from a config entry like `{id: 0, bus: ..., type: cns}`.

## Coding Conventions (from GEMINI.md)

- Filenames, directories, and namespaces: **lowercase** (e.g. `device_manager.hpp`, `namespace nvme`).
- Class names and function names: **PascalCase** (`DeviceManager`, `GetSnapshot`).
- Variables: **snake_case**. Class member variables end with a trailing underscore (`metadata_mutex_`, `current_snapshot_`).
- Language: C++ (version not yet pinned — match whatever the user chooses when they stand up the build system; the sibling `plas`/`svp3` projects in this workspace use C++17).

## Relationship to the Workspace

The parent `/home/cromshield/workspace/homework/CLAUDE.md` describes `plas` (C++17 hardware backend: I2C/I3C/PCI/CXL/…) and `svp3` (NVMe evaluation framework that consumes `plas`). `nexp` is a separate repo covering similar territory (NVMe evaluation) but is **not** a client of `plas` today — do not pull in `plas` APIs or the `svp3` 3-layer architecture unless the user asks for it. If the user later decides `nexp` should reuse `plas` for PCI BAR/config access, the parent CLAUDE.md documents the relevant interfaces (`plas::hal::pci::PciDevice`, `PciBar`, `PciConfig`, `PciTopology`).

## Build / Test

No build system exists yet. Do **not** invent `cmake`/`make`/`meson` commands — when the user starts the project, ask which toolchain and C++ standard they want before scaffolding.

# Feature List

This list is intended to drive development by breaking down high-level functional requirements into individual features that can be developed and integrated into the app piece-by-piece. This list is not organized by priority.

# General Application

* Cross-platform availability

   * Web app (via browser)

   * Offline native app (Electron-based for Windows/Mac/Linux)

* Local file-based storage

   * Human-readable YAML or JSON formats (.wh_proj, .wh_sch, etc.)

   * Autosave and manual save with "dirty" state tracking

   * No cloud storage, fully local and portable

* Git-friendly file structure

   * Files are structured to minimize merge conflicts

   * Semantic versioning support for projects

   * Optional .whignore file for managing large assets

* Undo/redo history system

   * Immutable state editing (copy-on-write)

   * Unlimited undo/redo stack with timestamps

* Extensible API for LLM integration

   * Fully documented JSON-based harness schema

   * Exposed API hooks for LLMs to generate/edit harnesses

   * Sandbox mode for simulated LLM-generated edits

* Responsive UI and theming

   * Light/dark modes

   * Zoom/pan for canvases

   * Layouts that adapt to screen size and OS

# Project Data

* Project creation and loading

   * Start from scratch

   * import .wh_proj

   * Import from external netlists or ECAD exports

* Project metadata

   * Name, description, tags

   * Versioning, author, date

* Multi-sheet (hierarchal) schematic support

   * Tabs or hierarchical tree view

   * Cross-sheet net referencing

* File structure

   * project.wh_proj – entry point

   * schematic.wh_sch, layout.wh_2d, layout.wh_3d, components.wh_lib, etc.

# Schematics

# Components

# Libraries

# 2D Routing

# 3D Routing

# Design Rule Checks

# Project Data Exports

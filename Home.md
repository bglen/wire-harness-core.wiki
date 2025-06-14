# Potential Product Names
## harness.io, wireharness.io, router.io, Wireframe

### One-sentence value proposition
* Addressing wire harness productivity issues.
* Supercharging wire harness design productivity.
* Design wire harnesses at lightning speed with a modern, cloud-free ECAD tool built for hardware pros.
* The fastest, most intuitive way to design wire harnesses—no cloud, no clutter.
* Harness design reimagined: intuitive, offline, and built for speed.

[[Product Marketing]]

---

# Product Description

* A cross-platform wire harness design tool for building hardware much quicker. Availible as a web app and Windows/Mac/Linux native offline app.

* Extremely intuitive for EEs familiar with ECAD workflows. The product follows a typical ECAD workflow, starting with netlist creation -> schematic layout -> schematic DRC -> 3D layout -> 3D DRC

* Cloud-free: human-readable design files allow native git integration into user's organizations. These design files can be created and uploaded to the tool, but we never store user design data, which is appealing for sensitive customers.

* Underlying code-based harness design API will allow future auto-generation of  harness components, and allow existing LLMs with API knowledge to easily automate busywork associated with harness design

* App integration with electronics distributors such as Octopart, Digikey, etc allow part data and harness component creation to be seamless (similar to RapidHarness). Local harness libraries are created. This will probably turn into the creation of a standard database of components that users can start off with.

* Maintain a single source of truth with native git integration.

* Detect, Identify, and resolve design issues with ECAD-like Design Rules

---

# Product Aspects 

* [[Feature List]]

* [[Library Components]]

* [[Schematics]]

* [[Design Rule Check]]

* [[Output Generation]]

## To Do

* load and parse project file into memory
* Populate [[Feature List]] with detailed functionality to develop dev tasks from
* [[library.wh_lib File Definition]]
* outline how [[Library Components]] and their relationships are defined
* outline how [[Design Rules Check]] works
* create, place, delete connector objects

## Done

* side-bar UI to allow basic functionality and tools
* basic grid scaling functionality in fabric.js
* [[Project File Formats]]
* define how [[Data Handling]] works
* wire-harness-electron builds from submodule wire-harness-core
* buildable Electron app via [wire-harness-electron](https://github.com/bglen/wire-harness-electron)
* project.wh_proj File Schemas
* schematic.wh_sch File Schemas

---

# Tech Stack

## Wire Harness Core

* Editor UI: [Shoelace Web Components](https://shoelace.style/)
* Canvas: [Fabric.js](https://fabricjs.com/)
* Project Files: [JSON](https://www.json.org/json-en.html), [YAML](https://yaml.org/)
* Project file validation: [ajv](https://ajv.js.org/), [JSON Schema](https://json-schema.org/)
* Immutable project data: [Immer](https://immerjs.github.io/immer/)

## Native App (Windows/Mac/Linux)

* [Electron](https://www.electronjs.org/) for cross platform native apps
* [electron-vite](https://electron-vite.org/) as a built tool for Electron and easy JS package bundling
* `vite-plugin-static-copy` plugin to make Shoelace assets publicly accesable
* wire-harness-core as a submodule

## Web App

### Front End

* Static HTML template with Bootstrap elements for everything outside the editor
* wire-harness-core as a submodule

### Backend

* Python + Flask (login, file uploads, routing)

---

# Directory Structure

```
wire-harness-core/
├── src/
│   ├── core/                        # Core logic: schema validation, state, undo/redo, etc.
│   │   ├── state/
│   │   │   ├── projectState.js      # Manages project data, undo/redo, dirty tracking
│   │   │   └── history.js           # Handles undo/redo stack logic
│   │   ├── io/
│   │   │   ├── loader.js            # Loads and parses .wh_proj files
│   │   │   ├── saver.js             # Save functionality (to disk or download blob)
│   │   │   ├── schemaValidator.js   # Uses AJV to validate against schemas
│   │   │   └── fileUtils.js         # Helpers for file type detection, path handling, etc.
│   │   └── schema/
│   │       └── project.schema.json  # JSON Schema for project.wh_proj
│   │
│   └── ui/                          # UI rendering logic (not tied to a specific framework)
│       ├── components/
│       │   ├── LoadButton.js        # File input and load handler
│       │   └── SaveButton.js
│       ├── canvas/                  # Canvas/grid rendering logic (e.g., Fabric.js or WebGL)
│       │   └── canvasManager.js
│       └── utils/
│           └── debounce.js
│  
├── README.md
└── .gitignore
```

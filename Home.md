# Product Description
* A cross-platform wire harness design tool for building hardware much quicker. Availible as a web app and Windows/Mac/Linux native offline app.

* Extremely intuitive for EEs familiar with ECAD workflows. The product follows a typical ECAD workflow, starting with netlist creation -> schematic layout -> schematic DRC -> 3D layout -> 3D DRC

* Cloud-free: human-readable design files allow native git integration into user's organizations. These design files can be created and uploaded to the tool, but we never store user design data, which is appealing for sensitive customers.

* Underlying code-based harness design API will allow future auto-generation of  harness components, and allow existing LLMs with API knowledge to easily automate busywork associated with harness design

* App integration with electronics distributors such as Octopart, Digikey, etc allow part data and harness component creation to be seamless (similar to RapidHarness). Local harness libraries are created. This will probably turn into the creation of a standard database of components that users can start off with.

# Feature List
[[Feature List]]

## To Do
* load and parse project file into memory
* Populate [[Feature List]] with detailed functionality to develop dev tasks from
* [[library.wh_lib File Definition]]
* create, place, delete connector objects

## Done
* basic grid scaling functionality in fabric.js
* [[Project File Formats]]
* define how [[Data Handling]] works
* wire-harness-electron builds from submodule wire-harness-core
* buildable Electron app via [wire-harness-electron](https://github.com/bglen/wire-harness-electron)
* project.wh_proj File Schemas
* schematic.wh_sch File Schemas

# Tech Stack

## Wire Harness Core
* Editor UI: vanilla JS to build a single-page app
* Canvas: [Fabric.js](https://fabricjs.com/)
* Project Files: [JSON](https://www.json.org/json-en.html), [YAML](https://yaml.org/)
* Project file validation: [ajv](https://ajv.js.org/), [js-yaml](https://nodeca.github.io/js-yaml/), [JSON Schema](https://json-schema.org/)
* Immutable project data: [Immer](https://immerjs.github.io/immer/)

## Native App (Windows/Mac/Linux)
* [Electron](https://www.electronjs.org/) for cross platform native apps
* wire-harness-core as a submodule

## Web App

### Front End
* Static HTML template with Bootstrap elements for everything outside the editor
* wire-harness-core as a submodule

### Backend
* Python + Flask (login, file uploads, routing)

### Other

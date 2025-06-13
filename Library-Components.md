# 📚 Wire Harness Library (`library.wh_lib`)

This document outlines the structure, philosophy, and component relationships in the `library.wh_lib` file used by the wire harness design tool. The library file defines all reusable harness components and their rules for valid usage.

---

## 📦 Component Types

Each entry in `library.wh_lib` represents a standalone physical part, described with a JSON object including metadata, specs, and optionally rules. These parts can then be referenced when building schematics or 3D layouts.

* [[Connectors]]
* [[Terminals]]
* [[Wires]]
* [[Splices]]
* [[Labels]]
* [[Sleeving / Looms]]
* [[Sealing Plugs]]
* [[Backshells]]
* [[Devices]]
* [[Connector Accessories]]
* [[In-line Components]]

YAML File containing project information and configuration data.

Example `project.wh_proj` file:
```
project:
  name: "ECU Main Harness"
  version: "1.0.0"
  created: "2025-06-06"
  author: "Brian Glen"
  description: "Main wiring harness for the ECU and peripherals."

settings:
  units: "mm"
  grid_size: 10
  wire_color_scheme: "by_signal_type"

files:
  schematic: "schematic.wh_sch"
  layout: "layout.json"
  bom: "bom.csv"

metadata:
  tags: ["ecu", "can", "sensor", "12v"]
  revision_history:
    - date: "2025-06-01"
      note: "Initial design"
    - date: "2025-06-05"
      note: "Added CAN transceiver nets"
```
## project

`name:` Name of the project

`version:` Semver version of the project

`created:` ISO date string of project creation

`author:` Human-friendly author name

`description:` A one-line summary of the project

## settings

`units:` Units for all lengths. Can be "mm" or "in". Defaults to "mm" if there is an error.

`grid_size:` Grid resolution for drawing/editing. Pixel size, must be 10, 20, or 50.

`wire_color_scheme:` Optional rendering hint. Can be "by_signal_type" or "manual".

## files

References to core project files. Filenames should be relative to the .wh_proj file

`schematic` Relative path for schematic.wh_sch file.

`library` Relative path for library.wh_lib file

`bom` Relative path for bom.csv file. If no BOM has been created, this can be `null`.

## metadata

`tags`

`revision_history`
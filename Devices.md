# Devices

Multi-connector embedded devices (e.g., sensors, ECUs). These can be off-the-shelf (OTA) and generated with a datasheet, or created by importing a device schematic, or manually created. Eventually, we would want to allow creation of devices with internal harnesses.

TODO: handle devices with bulkhead connectors, connectors attached to pigtails, and devices that have both.

## Fields:

* `type`: `"device"`

* `connectors`: array of part numbers

* `avg_current_draw`, `peak_current_draw`

* `mounting_type`
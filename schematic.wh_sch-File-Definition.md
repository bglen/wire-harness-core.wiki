JSON file containing wire harness schematic information

Example `schematic.wh_sch` file:

```
{
  "format": "wh_sch",
  "version": "1.0.0",
  "canvas": {
    "width": 2000,
    "height": 1500,
    "grid_size": 10,
    "units": "mm"
  },
  "objects": [
    {
      "id": "J1",
      "type": "connector",
      "x": 100,
      "y": 200,
      "rotation": 0,
      "name": "ECU",
      "pins": [
        { "id": "J1.1", "name": "CAN_H" },
        { "id": "J1.2", "name": "CAN_L" },
        { "id": "J1.3", "name": "GND" }
      ]
    },
    {
      "id": "J2",
      "type": "connector",
      "x": 500,
      "y": 200,
      "rotation": 0,
      "name": "Sensor",
      "pins": [
        { "id": "J2.1", "name": "CAN_H" },
        { "id": "J2.2", "name": "CAN_L" },
        { "id": "J2.3", "name": "GND" }
      ]
    },
    {
      "id": "W1",
      "type": "wire",
      "points": [[120, 210], [480, 210]],
      "net": "CAN_H"
    },
    {
      "id": "W2",
      "type": "wire",
      "points": [[120, 230], [480, 230]],
      "net": "CAN_L"
    },
    {
      "id": "W3",
      "type": "wire",
      "points": [[120, 250], [480, 250]],
      "net": "GND"
    },
    {
      "id": "L1",
      "type": "label",
      "x": 110,
      "y": 210,
      "text": "CAN_H"
    }
  ],
  "nets": [
    {
      "name": "CAN_H",
      "nodes": ["J1.1", "J2.1"]
    },
    {
      "name": "CAN_L",
      "nodes": ["J1.2", "J2.2"]
    },
    {
      "name": "GND",
      "nodes": ["J1.3", "J2.3"]
    }
  ],
  "metadata": {
    "created": "2025-06-06",
    "author": "Brian Glen",
    "description": "CAN Bus schematic connecting ECU and sensor module"
  }
}
```

### File

### 
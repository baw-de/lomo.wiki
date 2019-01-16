WORK IN PROGRESS
***
## Custom sources from file

### File format

    # [position in longitudinal chamber axis in meter 1] [length of influence in meter 1] [momentum factor 1]
    # [position in longitudinal chamber axis in meter 2] [length of influence in meter 2] [momentum factor 2]
    # ...
    [time in seconds 1] [inflow in m³/s 1] [time in seconds 2] [inflow in m³/s 2] ...
    ...

**Example**

    # 30.0 2.0 0.0
    # 35.0 2.0 0.0
    # 40.0 2.0 0.0
    # 45.0 2.0 0.0
    # 50.0 2.0 0.0
    1.0 10.0 1.0 10.0 1.0 0.0 1.0 5.0 2.0 10.0
    2.0 10.0 2.0 10.0 2.0 1.0 1.0 10.0 5.0 20.0
    ...

## Custom sources (API)
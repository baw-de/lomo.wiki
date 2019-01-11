## Custom sources from file

### File format

    # [position in longitudinal chamber axis in meter for each source]
    # [length of influence in meter for each source]
    # [momentum factor for each source]
    [[time in seconds] [inflow in m³/s] for each source]
    ...

**Example**

    # 30.0 35.0 40.0 45.0 50.0
    # 2.0 2.0 2.0 2.0 2.0
    # 0.0 0.0 0.0 0.0 0.0
    1.0 10.0 1.0 10.0 1.0 0.0 1.0 5.0 2.0 10.0
    2.0 10.0 2.0 10.0 2.0 1.0 1.0 10.0 5.0 20.0
    ...

## Custom sources (API)
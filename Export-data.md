## Export images
With `File > Export image...` it is possible to export the current chart to a PNG file. The image size corresponds to the size as shown on screen. A tag with the current time stamp, **LoMo** version, case author and description is added to the footer of the image. The case author and description can be edited in the `Miscellaneous` section in the parameter list.

## Export results
The results of the current simulation can be exported to a plain text file using `File > Export results...`. All data is separated with spaces. The first line will be the current time stamp, **LoMo** version, case author and description. In the second line the column headers are given:

    TIME[s] VALVE_OPENING[m,°,%] CHAMBER_WATER_LEVEL[m] FLOW_RATE[m^3/s] SLOPE[-] LONGITUDINAL_FORCE[N]
In **LoMo** it is possible to compare the results of the current simulation with
* results from a previous simulation with different parameters,
* exported results from another **LoMo** case and
* data from other sources (e.g. laboratory or field measurements).

## Snapshots
When selecting `File > Snapshot` the current results will be stored. After modifying the parameters of a **LoMo** case, the simulation can be restarted and the new results will be plotted in comparison with the stored results. The stored results will be shown with dashed lines. It is possible to take multiple snapshots. The dash pattern will change with each snapshot. One dot for the first snapshot, two dots for the second and so on. With `File > Clear comparison` all stored results are removed from the chart.

## Loading comparison data from files
When selecting `File > Load comparison data...`, a text file with results from another **LoMo** case or data from other sources can be loaded. The file structure has to correspond to the [[format of exported result files|Export data]]. The file has to include a line column header for all available data. Beside the `TIME `column, all other columns are optional. The units are not interpreted and are optional, too. The following examples show valid column header lines:

    TIME[s] VALVE_OPENING[m,°,%] CHAMBER_WATER_LEVEL[m] FLOW_RATE[m^3/s] SLOPE[-] LONGITUDINAL_FORCE[N]

    TIME VALVE_OPENING CHAMBER_WATER_LEVEL FLOW_RATE SLOPE LONGITUDINAL_FORCE

    TIME FLOW_RATE
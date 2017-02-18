# MACSMicroscopeControl Instructions

1. Calibrate the constants in the script declareConstants with the manual
program first, especially the T_FILL_GC_TO_PT and the times of flow from
the cleaning tubes to the PT.
2. The pressures MUST be kept fixed throughout the experiment after the
calibration.
3. When you call a function for MACS control, you must call allOff() after
it if you want the valves to be turned off after the time you entered.
4. If you want to abort a valve status before the entered time, press
Ctrl+C and run allOff() immediately.
5. The order in which the cells are run is the following
  1. declareConstants
  2. loadMicroscope
  3. setMicroscopePropertiesHama
  4. loadDaq.
  5. setExperimentInfo().
  6. setMicroscopePropertiesBeforeSnap;
     T_INITIAL = clock;
      This starts the clock, so it must be run when the GC measurement is
      started, or record the time at which the GC is when this cell is
      run.
  7. Presnapping
After these steps, the setup is ready for the image taking.
When you run the cell...


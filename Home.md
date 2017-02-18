# MACSMicroscopeControl Instruction

The main program is called MACSUniAndes_'date'.m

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
  1. (1) declareConstants
  2. (2) loadMicroscope
  3. (3) setMicroscopePropertiesHama
  4. (4) loadDaq.
  5. (5) setExperimentInfo. A dialog appears to enter the experiment information. When you click OK, the time for  the exeriment starts counting. So **you must enter the correct time difference with the LabView OD measurement program** in the corresponding text box of the dialog.
All the images and data is stored in the folder determined (by default it is C:/Users/Juan Arias/Desktop/MACS/), inside a folder whose name is the User Name entered in the dialog (we will refer to it as the user folder), and inside of it a folder whose name has the format yyyy-mm-dd_hh-mm-ss_'Media'_'Strain' we will refer to it as the experiment folder.
The experimentInfo file has the format experimentInfo_yyyy-mm-dd_hh-mm-ss_'User'_'Strain'.txt and it is saved in the experiment folder.
Inside the experiment folder two files are created whose names start both start with the format yyyy-mm-dd_hh-mm-ss_'Media'_'Strain'_ . Both files have the columns t_gc_pt_i, t_gc_pt_f, t_snaps_i, and t_snaps_f. The first's name ends with tanalysis.csv and has the corresponding times in minutes for each snap set measured from the beginning of the experiment. The second's name ends with tfriendly.csv and has the same times in the format mm-ss-fff (fff = thousandths of seconds)
  6. (6) setMicroscopePropertiesBeforeSnap
After this step the devices are ready for starting the first snaps set.
**Steps 7 (preSnapping), 8 (MACSing with snapping) and 9 (Cleaning) should be repeated for each snaps set.**
  7. (7) Presnapping
  8. (8) MACSing with snapping images.
For each snaps set, a folder is created inside the experiment folder with the format mm-ss-fff counted from the beginning of the experiment. Inside the folder two csv files are created whose names start with the format mm-ss-fff_ and have the columns t_rfp_snap t_rfp_exp t_gfp_snap t_gfp_exp with the time of each snap from the beginning of the snaps set and from the beginning of the experiment. Their names end in snapanalysis.csv and snapfriendly.csv according to the mentioned convention.
The images are saved with the superSegger format, where c1 and c2 are RFP and c3 is GFP.
  9. (9) Cleaning
  10. (10)Cleaning final. Run only at the end of the experiment
  11. (11) Close files
  12. Run (2a) unloadMicroscope to abort the experiment and before closing MATLAB.

The number in parentheses are the numbering of the main program.
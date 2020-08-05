**WORK IN PROGRESS / DRAFT**

# Disclaimer

This document is a quick start guide in order to help you setting up your BLTouch/3DTouch, it's a work in progress guide, dedicated to the Alfawise U30Pro only. It may contains misleading parts/inaccurate information or be out of date. Please double check what your are doing to avoid any damage to your printer.

# Installing the BLTouch/3DTouch

You'll need to print this support.
https://www.thingiverse.com/thing:3526108

# Firmware modifications

Here is the firmware diff:
```
diff --git a/Marlin/Configuration.h b/Marlin/Configuration.h
index 62fa372c0..27347004d 100644
--- a/Marlin/Configuration.h
+++ b/Marlin/Configuration.h
@@ -543,7 +543,7 @@
 #define X_MAX_ENDSTOP_INVERTING false // set to true to invert the logic of the endstop.
 #define Y_MAX_ENDSTOP_INVERTING false // set to true to invert the logic of the endstop.
 #define Z_MAX_ENDSTOP_INVERTING false // set to true to invert the logic of the endstop.
-#define Z_MIN_PROBE_ENDSTOP_INVERTING false // set to true to invert the logic of the probe.
+#define Z_MIN_PROBE_ENDSTOP_INVERTING true // set to true to invert the logic of the probe.
 
 /**
  * Stepper Drivers
@@ -736,7 +736,7 @@
 /**
  * The BLTouch probe uses a Hall effect sensor and emulates a servo.
  */
-//#define BLTOUCH
+#define BLTOUCH
 
 /**
  * Enable one or more of the following if probing seems unreliable.
@@ -782,8 +782,8 @@
  *      O-- FRONT --+
  *    (0,0)
  */
-#define X_PROBE_OFFSET_FROM_EXTRUDER -30  // X offset: -left  +right  [of the nozzle]
-#define Y_PROBE_OFFSET_FROM_EXTRUDER -3  // Y offset: -front +behind [the nozzle]
+#define X_PROBE_OFFSET_FROM_EXTRUDER -35  // X offset: -left  +right  [of the nozzle]
+#define Y_PROBE_OFFSET_FROM_EXTRUDER -5  // Y offset: -front +behind [the nozzle]
 #define Z_PROBE_OFFSET_FROM_EXTRUDER 0   // Z offset: -below +above  [the nozzle]
 
 // Certain types of probes need to stay away from edges
@@ -829,7 +829,7 @@
 #define Z_PROBE_OFFSET_RANGE_MAX 20
 
 // Enable the M48 repeatability test to test probe accuracy
-//#define Z_MIN_PROBE_REPEATABILITY_TEST
+#define Z_MIN_PROBE_REPEATABILITY_TEST
 
 // For Inverting Stepper Enable Pins (Active Low) use 0, Non Inverting (Active High) use 1
 // :{ 0:'Low', 1:'High' }
@@ -910,7 +910,7 @@
 #if ENABLED(MIN_SOFTWARE_ENDSTOPS)
   #define MIN_SOFTWARE_ENDSTOP_X
   #define MIN_SOFTWARE_ENDSTOP_Y
-  #define MIN_SOFTWARE_ENDSTOP_Z
+  //#define MIN_SOFTWARE_ENDSTOP_Z
 #endif
 
 // Max software endstops constrain movement within maximum coordinate bounds
@@ -922,7 +922,7 @@
 #endif
 
 #if ENABLED(MIN_SOFTWARE_ENDSTOPS) || ENABLED(MAX_SOFTWARE_ENDSTOPS)
-  //#define SOFT_ENDSTOPS_MENU_ITEM  // Enable/Disable software endstops from the LCD
+  #define SOFT_ENDSTOPS_MENU_ITEM  // Enable/Disable software endstops from the LCD
 #endif
 
 /**
@@ -984,7 +984,7 @@
  */
 //#define AUTO_BED_LEVELING_3POINT
 //#define AUTO_BED_LEVELING_LINEAR
-//#define AUTO_BED_LEVELING_BILINEAR
+#define AUTO_BED_LEVELING_BILINEAR
 //#define AUTO_BED_LEVELING_UBL
 //#define MESH_BED_LEVELING
 
@@ -992,7 +992,7 @@
  * Normally G28 leaves leveling disabled on completion. Enable
  * this option to have G28 restore the prior leveling state.
  */
-//#define RESTORE_LEVELING_AFTER_G28
+#define RESTORE_LEVELING_AFTER_G28
 
 /**
  * Enable detailed logging of G28, G29, M48, etc.
@@ -1029,7 +1029,7 @@
 #if ENABLED(AUTO_BED_LEVELING_LINEAR) || ENABLED(AUTO_BED_LEVELING_BILINEAR)
 
   // Set the number of grid points per dimension.
-  #define GRID_MAX_POINTS_X 3
+  #define GRID_MAX_POINTS_X 7
   #define GRID_MAX_POINTS_Y GRID_MAX_POINTS_X
 
   // Set the boundaries for probing (where the probe can reach).
@@ -1084,7 +1084,7 @@
   //===========================================================================
 
   #define MESH_INSET 10          // Set Mesh bounds as an inset region of the bed
-  #define GRID_MAX_POINTS_X 3    // Don't use more than 7 points per axis, implementation limited.
+  #define GRID_MAX_POINTS_X 7    // Don't use more than 7 points per axis, implementation limited.
   #define GRID_MAX_POINTS_Y GRID_MAX_POINTS_X
 
   //#define MESH_G28_REST_ORIGIN // After homing all axes ('G28' or 'G28 XYZ') rest Z at Z_MIN_POS
@@ -1151,7 +1151,7 @@
 // - Move the Z probe (or nozzle) to a defined XY point before Z Homing when homing all axes (G28).
 // - Prevent Z homing when the Z probe is outside bed area.
 //
-//#define Z_SAFE_HOMING
+#define Z_SAFE_HOMING
 
 #if ENABLED(Z_SAFE_HOMING)
   #define Z_SAFE_HOMING_X_POINT ((X_BED_SIZE) / 2)    // X point for Z homing when homing all axes (G28).

diff --git a/Marlin/power_loss_recovery.h b/Marlin/power_loss_recovery.h
index 9f85f2949..4bf806d8d 100644
--- a/Marlin/power_loss_recovery.h
+++ b/Marlin/power_loss_recovery.h
@@ -56,10 +56,10 @@ typedef struct {
     int16_t fanSpeeds[FAN_COUNT];
   #endif
 
-  //#if HAS_LEVELING
-  //  bool leveling;
-  //  float fade;
-  //#endif
+  #if HAS_LEVELING
+    bool leveling;
+    float fade;
+  #endif
 
   // Command queue
   uint8_t cmd_queue_index_r, commands_in_queue;
```

# Configuration and setup

Install a millimeter graph paper on the bed, it has be aligned with the X and Y axis. Lower the nozzle onto the bed (make sure it's cold). Send the following gcode to the printer: `M280 P0 S10`, it will push out the BLTouch/3DTouch probe. Now you can mark on the paper the position of the pin and the nozzle and calculate the offset between them for the X and Y axis. Based on the values found you may update your firmware X_PROBE_OFFSET_FROM_EXTRUDER and Y_PROBE_OFFSET_FROM_EXTRUDER values.

The Z offset is easier to configure with gcode and to be stored in the printer memory has it may vary (bed change, etc...). You must use a software like pronterface in order to measure the offset.
Do a simple homing on each axis. After the Z homing, move the head of X_PROBE_OFFSET_FROM_EXTRUDER on X axis and Y_PROBE_OFFSET_FROM_EXTRUDER on Y axis in order to place the nozzle just above the point where the Z homing was made. Then lower it until the nozzle touch the bed. You must find a negative value. We will store this value with the following gcode `M851 Z-2.10` (example with a -2.10mm offset).

Now just launch a `G29` the printer should do an auto bed levelling. After it finished send a `M500` to save the data to the printer memory.

# Initial gcode

```
; -- START GCODE --
G21        ;metric values
G90        ;absolute positioning
M82        ;set extruder to absolute mode
M107       ;start with the fan off
G28 X0 Y0  ;move X/Y to min endstops
G28 Z0     ;move Z to min endstops
M420 S1    ;enable bedleveling
G0 X0 Y0 F1000          ;go back to origin
G1 Z1 F1000             ;move up slightly
G1 Y60.0 Z0 E9.0 F1000.0;intro line
G1 Y100.0 E21.5 F1000.0 ;continue line
G92 E0                  ;zero the extruded length again
G1 F80
;Put printing message on LCD screen
M117 Printing...
; -- end of START GCODE --
```
Instruction List for the Chiller 





Set Power ON/OFF: SO#
If turn on, # = 1 (Running)
If turn off, # = 0 (Standby) 
Returns !

Set Set Point: SS###.##
Returns ! 
# = any integer from 0-9
 
Set Restart Power Status: SW#
Returns !
If Restart, # = 1
If Standby, # = 0

Set Command Echo: SE#
Returns ! 
If set on, # = 1 
If set off, # = 0
Essentially allows you to see what you type into putty 

Set Internal/External Control: SJ#
Returns ! 
If set to External, # = 1 
If set to Internal, # = 0

Set Low Alarm: SL###.##
Returns !
Will set up an alarm that will activate when the fluid in chiller is below this number 

Set High Alarm: SH###.##
Returns !
Will set up an alarm that will activate when the fluid in chiller is above this number 

Set Pump Speed: SM#
Returns !
Must be entered in increments of 5, 100 is the max 

Read Pump Speed: RM 
Will return (+##) based on current pump speed in settings. 
Does not change if chiller screen is currently on settings. 

Read Set Point Temperature: RS
Returns (+##.##) based on current temperature, will change based on temperature unit 

Read Temperature Unit: RU 
Returns (F) or (C) based on whether the chiller is currently reading Fahrenheit or Celsius
Only way to switch between temperature scales is on the chiller itself

Read Operating Status: RO 
If Running: # = 1
If Standby: # = 0

Read Internal Temperature: RT
Returns (+##.##) based on current temperature, will change based on temperature unit 

Read External Temperature: RR
Returns (+##.##) based on current temperature, will change based on temperature unit
Works only if temperature probe is connected

Read Alarm Status: RF
If No Faults, # = 0
If Fault, # = 1

Read the Auto-Cool Set Point: RA
Returns (+##.##) based on the Set Point temperature, can be changed with SSiii.ii command
Auto Cool is the bath temperature where the refrigeration will start 

Reading Program
Read Program Status: RG
If Running: # = 1
If Standby: # = 0
If Paused: # = 2 

Read Number of Program Running: RV
Returns P#

Read Number of Steps Program Running: Rs
Returns #
Returns the number of 

Read Number of Loops in Program Running: RK
Returns #

Read Current Program Step: RC
Returns #

Read Current Program Loop: RI 
Returns # 


Read Elapsed Time from Program Start: RE
Format is h:mm:ss
Returns #-##-##

Read Firmware Version: RB
Returns #.##.## based on the current firmware version 

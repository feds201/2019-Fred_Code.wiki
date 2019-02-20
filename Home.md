Welcome to the 2019-Code wiki!

Sat 2/16
  Ball pickup wrist:
    1. Determined that encoder count was reverse of motor direction. Used SetPhase(true); to reverse encoder such that motor and encoder were in sync.
    2. Set P gain to 0.6. Resulted in steady state offset of ~75 counts. 
    3. Need to determine talon SRX output values and update rate if we want to tune I term to eliminate steady state error.
    4. Both Master and Slave motors for wrist are set to no-invert
    5. Down position on wrist is == 900
    6. Up position on wrist == -50
    7. Logs updated to collect error, current, and additional data from motors.
    
Sun 2/17    
    General:
    1. Limit switches are inverted such that when switch is not depressed (open circuit), input == 1, when switch is depressed (closed circuit), input == 0
    2. Revise robot loop time to 0.05 s (50ms) to increase head space
    3. Break mode for current reduction? Ask Andy what was done here.
    4. Need gear ratio, and tipping angle to calculate maximum acceleration and velocity. (no longer required)
    
    Ball pickup wrist:
    1. Wrist needs to be 3 position. Down (900 counts), Up (50 counts), Home (-50 counts). Due to the wrist leaning back 
       above the elevator frame when the elevator is deployed, it needs to set slightly forward so that it doesn't strike 
       the elevator frame on the way down and cause damage/misalignment.
    2. No limit switch for ball detection. Added current spike to create latch that switches from ball pickup speed, to 
       ball holding speed.
    
  Elevator:
    1. Revise elevator positions to 6 and remove hatch present dependency for desired position. Operator will have to 
       cycle through all possible postions. Convert override on elevator controls to be fine motor control. Operator will 
       use the steps to get to the desired height, and use the override if small adjustments are needed.
    2. Elevator will need to be PID, as the elevator will slide down slowly with robot movement due to gravity. PID will 
       allow for proper hold current.
    
  Hatch Pickup:
    1. Limit switch can be released, but hatch still present due to ejector pin spacing.
    2. Remove limit switch interlock from code since this eliminates use of pins when hatch is hanging off partially
    3. Elevator height for human player station ~-7000 encoder counts. Check during game if this can be lower to help with 
       placing hatch higher.
  
Mon 2/18

  Elevator:
    1. Limit switches installed, however top limit switch is causing mechanical interference. 
    2. PID tuning, P=0.6?
    3. Encoder counts were used to determine positions. 
      a. Top limit switch (before removed) == -28654/-28687 (using -28600), 71.5" from floor to bottom of hatch rail.
      b. Bottom limit switch (used for zero) == 0, 9" from floor to bottom of hatch rail.
      c. Mid point 1 == -12262/-12096 == 36"/35.25" from floor to bottom of hatch rail
      d. Mid point 2 == -17000 == 50" from floor to bottom of hatch rail
      e. Distance between bottom of hatch rail and bottom of ball rail == 10"
      f. ~460 encoder counts / inch of elevator movement. Relatively small amount of mechanical slop.
    4. Hold current for elevator <3A (need to check)?
    5. Elevator converted to 5 positions:
      a. Home/Cargo Low == 0, 0 encoder counts
      b. Hatch Low == 1, 7000 encoder counts (human player pick up for both hatch and cargo, low rocket, cargo ship)
      c. Cargo Mid == 2, 13000 encoder counts (2nd cargo level on rocket)
      d. Hatch Mid == 3, 20000 encoder counts (2nd hatch level on rocket)
      e. Cargo/Hatch High == 4, 28500 encoder counts (3 hatch and cargo level on rocket)
  
  Hatch Pickup:
    1. When ejector pins are out, limit use of elevator. Pins were caught inside of rocket because the hatch was too low/off center. Elevator was used to try to adjust and that caused the pin to get bent.  Consider requesting that mechanical move them closer together.
    2. Limit switch is not serving a purpose, since it cannot reliably detect hatch present.
    
 Tues 2/9
  
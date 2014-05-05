This is the documentation for how the code is structured and flows.   


#I/O 
- This is a breakdown of what Commands are tied to each button and joystick.

##Left Joystick
###Trigger
 - it was decided that the trigger buttons should not be used because they are easy to hit accidentally

##Right Joystick
###Trigger
 - it was decided that the trigger buttons should not be used because they are easy to hit accidentally


#Subsystems
are individual components of the the robot that can be linked together by commands.
- Subsystem descriptions should be formatted as such
Title 
Constructor Arguments
Public Variables
Public Methods
Private Variables
Private Methods

Instances of the subsystem with the constructor arguments used to define them.

###Chassis
####Constructor Arguments
 - none

####Public Variables
 - none

####Public Methods

**Chassis();** - Constructor, This creates a new instance of the class, new instances of all the private member variables and initializes all pertinent values.

**void InitDefaultCommand();** - 

**void autoDriveSystem(float _left_, float _right_);** - This function is to be used ONLY in autonomous mode to drive the robot.

  1.   _float left_ - Used to pass in the speed of the left side drive motor, a value of 1 is full speed, .5 is half speed. Values range from -1.0 to 1.0

  1.  _float right_ - Used to pass in the speed of the right side drive motor, a value of 1 is full speed, .5 is half speed. Values range from -1.0 to 1.0

**void Chassis::driveWithJoystick(Joystick *stickL, Joystick *stickR);** - This is used to drive the robot in using Tank Mode (each joystick is tied to one set of wheels).

  1.  _Joystick *stickL_ - is a pointer to an instance of the Joystick class, the instance pointed to by this pointer will be tied to the Left side drive wheels.

  1.  _Joystick *stickR_ - is a pointer to an instance of the Joystick class, the instance pointed to by this pointer will be tied to the Right side drive wheels. 

**void precisionDriveSystem(Joystick *stickL, Joystick *stickR);**- This is for precision driving using Tank Mode (each joystick is tied to one set of wheels).  The joystick inputs should be halved. 
Currently, the precisionDrive will not switch back.

  1.  _Joystick *stickL_ - is a pointer to an instance of the Joystick class, the instance pointed to by this pointer will be tied to the Left side drive wheels.

  1.  _Joystick *stickR_ - is a pointer to an instance of the Joystick class, the instance pointed to by this pointer will be tied to the Right side drive wheels. 


####Private Variables

  _RobotDrive *robotDrive;_ - This is a pointer to an instance of a class (RobotDrive) native to WPILIB. In the configuration we have used (The class has multiple parameterized  constructors, called constructor overloading) it creates a class that refers to a chassis that uses a two motor differential drive for steering.

  Jaguar *frontLeftMotor - This is a pointer to an instance of a class (Jaguar) native to WPILIB. In the configuration we have used (The class has multiple parameterized  constructors, called constructor overloading) it creates a class that refers to a Jaguar Motor Controller run off of the digital sidecar.


  Jaguar *frontRightMotor; - This is a pointer to an instance of a class (Jaguar) native to WPILIB. In the configuration we have used (The class has multiple parameterized  constructors, called constructor overloading) it creates a class that refers to  a Jaguar Motor Controller run off of the digital sidecar.

###Private Methods
None


###Winch 
####Constructor Arguments-
none
####Public Variables-
none
####Public Methods-
**void InitDefaultCommand**

**void Retract()**

Pulls back the winch

**void Release()**

Releases the launcher

**void RetractHold();**

Holds launcher in a retracted state without the winch running

**void StopEverything();**

Stops the winch and relays so that system does not retract or launch

**bool ReadWinchRetractLimitSwitch()**

gets information from the retract limit switch to see if it has been tripped.

**bool ReadWinchExtendLimitSwitch()**

gets information from the extend limit switch to see if it has been tripped.

####Private Variables
DoubleSolenoid *winchSol;

1. *winchSol- This is for initiating the retraction or release of the launcher.

Jaguar *winchMotor;

1. *winchMotor- Actually retracts the motor for retracting.

DigitalInput *retractLimitSwitch, *extendLimitSwitch;

1.*extendLimitSwitch-when hit, stops the winch from releasing further
1.*retractLimitSwitch-when hit, stops the winch from retracting further


JoystickButton(driveStickR, THUMB_BUTTON_UP);- This button releases the winch.
JoystickButton(driveStickR, THUMB_BUTTON_DOWN);- This button retracts the winch.


###Loader
####Constructor Arguments-
none
####Public Variables-
none
####Public Methods
**void InitDefaultCommand()**
**void RunLoader()**
Turns the feeder motor counterclockwise to bring ball in.
**void Eject()**
Makes the feeder motor run clockwise to spit the ball out
**bool ReadLoaderRetractLimitSwitch()**
gets information from the retract limit switch to see if it has been tripped or not
**bool ReadLoaderExtendLimitSwitch()**
gets information from the extend limit switch to see if it has been tripped or not
**void RaiseLoader()**
sets the loader solenoid to reverse which will make the loader mechanism raise
**void LowerLoader()**
sets the loader solenoid to forward which will make the loader mechanism lower
**void StopLoader()**
stops the loader solenoid which stops the loader mechanism from raising or lowering
**void StopEverything()**
Stops the feeder motor and stops the loader solenoid preventing the feeder mechanism from running, raising or lowering.

####Private Variables-
*DoubleSolenoid *loaderSol;
1.*loaderSol-
Initiates the reversal or release of the double solenoid to raise or lower the feeder respectively.

Jaguar*feederMotor
*feederMotor-
Runs the motor on the feeding mechanism. 

DigitalInput *retractLimitSwitch, *extendLimitSwitch;

1. *retractLimitSwitch- when hit, stops the lowering of the feeding mechanism
1. *extendLimitSwitch-when hit, stops the raising of the feeding mechanism

JoystickButton(driveStickR, LEFT_SIDE_UP)-WhenPressed(new ExtendLoaderCommand());

JoystickButton(driveStickR, LEFT_SIDE_DOWN)-WhenPressed(new RetractLoaderCommand());

JoystickButton(driveStickL,THUMB_BUTTON_LEFT)-WhenPressed(new ActivateLoader())

JoystickButton(driveStickL,THUMB_BUTTON_RIGHT)-WhenPressed(new EjectLoader());

JoystickButton(driveStickL,THUMB_BUTTON_UP)-WhenPressed(new StopEverything())
####Private Methods

none



###WinchSubsystem

####Constructor Arguments

none

####Public Variables

none

####Public Methods

**void Retract()** - Reverses the double solenoid and activates the winch motor

**void RetractHold()** - Keeps the double solenoid in reverse, but stops the motor

**void Release()** - Sets the double solenoid in forward and stops the motor

**void StopEverything()** - Sets the double solenoid off and stops the winch motor

**bool ReadWinchRetractLimitSwitch()** - Checks to see if the catapult is too far inward; true if it is

**bool ReadWinchExtendLimitSwitch()** - Checks to see if the catapult is extended too far; true if it is

####Private Variables

DoubleSolenoid *sol1 - controls whether the winch should pull the catapult back or release it

Jaguar *winchMotor - Motor which pulls the catapult backward

DigitalInput *retractLimitSwitch, *extendLimitSwitch - Used to see if the catapult is outside of a certain range

####Private Methods

none



###DriverStationLCDSystem

####Constructor Arguments

none

####Public Variables

none

####Public Methods

**void ClearLCD()** - Prints empty values to clear the user console

**void updateLCD(int, Gyro*, Encoder*, Encoder*, ADXL345_I2C*)** - updates the user console with all sensor data

**void testUpdate(char*)** - Updates the user console with a debug string

####Private Variables

DriverStationLCD *dsLCDSystem - contains the instance of the the user console

####Private Methods

none

#Commands

###ActivateLoader

####Constructor Arguments

none

####Subsystem tied to

LoaderSubsystem

####Variables

none

####Description of execution

Execute activates the RunLoader command in LoaderSubsystem and then ends the command.

###AutoDoNothing

####Constructor Arguments

none

####Subsystem tied to

none - tied to autonomous

####Variables

none

####Description of execution

Activates during autonomous; just waits for 1 millisecond and exits

###DeactivateLoader

####Constructor Arguments

none

####Subsystem tied to

LoaderSubsystem

####Variables

none

####Description of execution

Activates the StopEveything function in LoaderSubsystem and then exits.

###DriveWithJoystick

####Constructor Arguments

none

####Subsystem tied to

chassisSubsytem

####Variables

none

####Description of execution

Calls chassis and sets teleop drive to use the joysticks

###EjectLoader

####Constructor Arguments

none

####Subsystem tied to

loaderSubsystem

####Variables

none

####Description of execution

sets the loader to eject mode

###EmergencyStop

####Constructor Arguments

none

####Subsystem tied to

chassisSubsystem, loaderSubsystem, winchSubsystem

####Variables

none

####Description of execution

Sets each subsystem to StopEverything mode

###ExtendLoaderCommand

####Constructor Arguments

none

####Subsystem tied to

loaderSubsystem

####Variables

none

####Description of execution

sets the loaderSubsytem to the LowerLoader state

###HoldWinch

####Constructor Arguments

none

####Subsystem tied to

winchSubsystem

####Variables

none

####Description of execution

sets the winchSubsystem to the RetractHold state

###PrecisionDrive

####Constructor Arguments

none

####Subsystem tied to

chassisSubsystem

####Variables

none

####Description of execution

does nothing

###PullBackWinch

####Constructor Arguments

none

####Subsystem tied to

none but should be winchSubsystem

####Variables

bool should_exit;

####Description of execution

checks the state of the solenoids of the loader. If the solenoids read that the loader is extended and the limit switches have not been switched (reads false), the winch will pull down. Else, the winch will hold. 


#Autonomous

Activates AutonomousScheduler, which drives the robot forward a few feet and stops. This utilizes AutoDriveXs.



#-=-=-Template for documentation-=-=-

###Subsystem

####Constructor Arguments

int exampleVariable - Description

####Public Variables

int exampleVariable - Description

####Public Methods

**void exampleMethod()** - Description

####Private Variables

int exampleVariable - Description

####Private Methods

**void exampleMethod()** - Description


###Command

####Constructor Arguments

int exampleVariable - Description

####Subsystem tied to

exampleSubsystem

####Variables

int exampleVariable - Description

####Description of execution

Description

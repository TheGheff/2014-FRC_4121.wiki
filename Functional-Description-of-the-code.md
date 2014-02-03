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


##Winch 
###Constructor Arguments-
none
###Public Variables-
none
###Public Methods-
####void InitDefaultCommand 
####void Retract()
Pulls back the winch
####void Release()
Releases the launcher
####void RetractHold();
Holds launcher in a retracted state without the winch running
####void StopEverything();
Stops the winch and relays so that system does not retract or launch
###Private Variables
Relay *relay1, *relay2;

1. *relay1- This is for initiating the retraction of the launcher.

1. *relay2- This is the relay for releasing the launcher.

Jaguar *winchMotor, *feederMotor;

1. *winchMotor- Actually retracts the motor for retracting.

1. *feederMotor- Runs the wheels which pulls the ball back.



###Extend Relay

DISENGAGE_WINCH - This launches the catapult.

JoystickButton(driveStickR, THUMB_BUTTON_UP);- This button releases the winch.

###Retract Relay

ENGAGE_WINCH - Initiates pulling the launcher back in preparation to shoot.

JoystickButton(driveStickR, THUMB_BUTTON_DOWN);- This button retracts the winch.

##Feeder
###Constructor Arguments-
LoaderSubsystem() : Subsystem("LoaderSubsystem") {
Loader subsystem constructor
###Public Variables-

###Public Methods
####void InitDefaultCommand()
####void LoaderOn()
Turns the feeder motor on.
####void LoaderOff()
Turns the feeder motor off.
####void RelayExtend()
Makes sure the solenoid is retracted and then extends the solenoid.
####void RelayRetract()
Makes sure the solenoid is extended so that it can be retracted.
####void StopEverything()
Stops the motor and prevents retraction and extension.

###Private Variables-
####Relay*extendSolenoid, *retractSolenoid
1.*extendSolenoid-
Initiates the extension of the solenoid on the feeder.
2.*retractSolenoid
Initiates the retraction of the solenoid on the feeder.

####Jaguar*feederMotor
1.*feederMotor-
Runs the motor on the feeding mechanism. 

###Private Methods
#Commands


#Autonomous



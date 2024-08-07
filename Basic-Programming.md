# General Programming stuff
**By Jack, Ryan, and Ishan**

* [Link](https://docs.wpilib.org/en/stable/index.html) to WPILib docs
  * [Link](https://docs.wpilib.org/en/stable/docs/software/vscode-overview/3rd-party-libraries.html) to how to install libraries on WPILib VS code
  *  PID: [more in-depth link](https://docs.wpilib.org/en/stable/docs/software/advanced-controls/controllers/pidcontroller.html)
* [Link](https://v6.docs.ctr-electronics.com/en/stable/) to CTRE docs

**Solenoids:**

* Class: `DoubleSolenoid`
  * Import:&#x20;
    * `import edu.wpi.first.wpilibj.DoubleSolenoid;`
  * Initialization:
    * `DoubleSolenoid solenoid = new DoubleSolenoid(PneumaticsModuleType.CTREPCM, forwardChannel, reverseChannel);`
  * Usage:&#x20;
    * Extend:
      * `solenoid.set(DoubleSolenoid.Value.kForward);`
    * Retract:
      * `solenoid.set(DoubleSolenoid.Value.kReverse);`


**Motors**:

* Classes:  `TalonFX`, `WPI_TalonSRX`
  * Mechanical-speak: Falcon/Falcon 500
  * Programming speak: `TalonFX`
  * Mechanical-speak: Any other CTRE motor type (it will be connected to a talon SRX controller)
  * Programming speak: `WPI_TalonSRX`
* Imports:
  * `import com.ctre.phoenix6.hardware.TalonFX;`
  * `import com.ctre.phoenix.motorcontrol.can.WPI_TalonSRX;`
* Initialization:
  * `TalonFX motorFX = new TalonFX(motorPort);`
  * `WPI_TalonSRX motorSRX = new WPI_TalonSRX(motorPort);`
* Usage (for both):
  * Speed:
    * `motorFX.set(speed);`
    * `motorSRX.set(speed);`
* Built-in PID:
  * Setup:
    * `motorFX.config_kP(0, kP); //kP being the P value`
    * `motorSRX.config_kP(0, kP); //kP being the P value`
    * `// other PID values are config_kI, config_kD, and config_kF.`
* Usage:
  * `public void setDesiredMotorDegree(double degree) {` &#x20;
  * &#x20;`int motorPosFX = (int) ((2048 / 360) * degree);`&#x20;
  * &#x20;`motorFX.set(ControlMode.MotionMagic, motorPosFX);`&#x20;
  * &#x20;`int motorPosSRX = (int) ((2048 / 360) * degree);`
  * &#x20;`motorSRX.set(ControlMode.MotionMagic, motorPosSRX);}`
  * The `TalonFX` and `TalonSRX `motor encoders record data **2048** **units per revolution**. The function `.getSelectedSensorPosition()` will return the encoder’s position since it was last reset. The encoder is not constrained to **0-2048**.
    * We don't need to think about this anymore, since with phoenix v6, CTRE units changed to pure rotations as opposed to the # of pulses per full revolution. This is true unless we use a motor controller that requires Phoenix v5 (i.e. a `(WPI_)TalonSRX`).


[**Limelight**](https://docs.limelightvision.io/docs/docs-limelight/getting-started/summary)

* **Uses LimelightHelpers**:
  * To access network tables data easily from the limelight's json file
* Imports:
  * Copy the LimelightHelpers File from the limelight page.
* Usage:
  * Pose Estimation example from LimelightHelpers [docs](https://docs.limelightvision.io/docs/docs-limelight/apis/limelight-lib).
![image](https://github.com/user-attachments/assets/91cc3c64-183f-4f88-841f-3a5a73753eff)


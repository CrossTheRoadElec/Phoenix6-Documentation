New for 2027
============

CTR Electronics recognizes the importance of a robust, high-performance, and flexible software ecosystem. This year, we have made many focuses on the upcoming Systemcore changes, as well as adding new features and functionality to take advantage of the new capabilities. We are excited to present our 2027 release of Phoenix 6!

Firmware for the 2027 release of Phoenix 6 can be found by selecting "2027" in the firmware selection menu.

The API vendordep for 2027 is available under ``https://maven.ctr-electronics.com/release/com/ctre/phoenix6/latest/Phoenix6-frc2027.1-1-latest.json``.

Users will need to update both firmware and API to make use of these features.

.. note:: This changelog is intended to highlight the major additions to the Phoenix 6 ecosystem. For a detailed list of changes and bug fixes, visit the `API changelog <https://api.ctr-electronics.com/changelog>`__.

API
---

Breaking Changes
^^^^^^^^^^^^^^^^

2027 is a big year for FRC with the move to the Systemcore robot controller. Many of our API changes align Phoenix 6 with the 2027 WPILib release. We recommend reading through this list before porting a robot project.

- Phoenix 6 2027 supports the Systemcore and **no longer supports the roboRIO**.
- LabVIEW is no longer a supported language.
- Windows ARM64 is now a supported platform in both simulation and hardware-attached simulation.
- Device constructors accepting a CAN bus string have been removed, as well as the constructors that only accept a device ID. All devices must now be constructed with a ``CANBus`` object.
- ``TalonFX`` and ``TalonFXS`` ``set()`` has been renamed to ``setThrottle()``, ``get()`` to ``getThrottle()``, and ``setNeutralMode()`` to ``configNeutralMode()``. ``disable()`` has also been removed; users can call ``stopMotor()`` instead.
- Swerve APIs now use "velocity" in place of "speeds" to match WPILib. For example, ``ApplyRobotSpeeds`` is now ``ApplyRobotVelocity``, ``SwerveDriveState.Speeds`` is now ``SwerveDriveState.Velocity``, and ``SwerveDriveState.ModuleStates`` is now ``SwerveDriveState.ModuleVelocities``.
- ``SwerveDrivetrainConstants.CANBusName`` and ``DifferentialMotorConstants.CANBusName`` have been renamed to ``Network`` and now accept a ``CANBus`` object.
- Swerve now uses the new WPILib field coordinate system where the origin is at the center of the field, and +X points towards the Blue Alliance. As a result, the ``BlueAlliance`` perspective has been replaced with the ``RedAlliance`` perspective. Additionally ``setOperatorForwardDirection`` now accepts a WPILib ``Alliance`` to ease this transition; ``setOperatorForwardDirectionCustom`` can be used for custom values (typically 0 deg for Red, 180 deg for Blue).
- Support for ``SimpleDifferentialMechanism`` has been removed due to low usage and expanded support for CAN FD.
- ``HootReplay.loadFile()`` and ``closeFile()`` have been replaced with constructing a ``HootReplay`` object and calling ``close()``. The ``CANBus`` constructors accepting a hoot log have been removed.
- ``SignalLogger`` write functions now accept a timestamp as the last optional parameter instead of a latency.
- ``Utils.fpgaToCurrentTime()`` and ``Utils.currentTimeToFPGATime()`` have been removed, as Phoenix 6 and WPILib now share the same timebase. Additionally, ``Utils.getSystemTimeSeconds()`` has been renamed to ``Utils.getMonotonicTimeSeconds()``.
- ``Unmanaged.feedEnable()`` now takes seconds in all languages.
- Device APIs now implement the WPILib ``TelemetryLoggable`` interface instead of ``Sendable``.

Systemcore Support
^^^^^^^^^^^^^^^^^^

Phoenix 6 fully supports the 5 built-in Systemcore CAN buses and the 20 Motioncore CAN buses, alongside CANivore®. The native buses can be selected using the WPILib ``CANPort`` enum.

.. code-block:: java

   /* devices on the built-in Systemcore CAN bus S2 */
   private final CANBus systemcoreBus = new CANBus(CANPort.CAN_S2);
   /* devices on a CANivore named "canivore" */
   private final CANBus canivore = new CANBus("canivore");

   private final TalonFX elevatorLeader = new TalonFX(20, systemcoreBus);
   private final TalonFX intakeRoller = new TalonFX(30, canivore);

When a ``CANBus`` is constructed with an empty string, Phoenix 6 uses ``can_s2`` on the Systemcore.

``BaseStatusSignal.waitForAll()`` and ``refreshAll()`` are both functional on every CAN bus on the Systemcore and can be called with signals spread across different CAN buses. Devices with Timesync® active are synchronized across all CAN buses.

Experimental Systemcore CTRE FD Support
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

CAN FD features on Phoenix 6 devices connected to a Systemcore native CAN bus are only available using an :ref:`experimental enablement package <docs/installation/installation-frc:experimental native systemcore can fd support>` on the S2 CAN port. Experimental CAN FD support can then be enabled on the Systemcore S2 CAN port by calling ``CANBus.setSystemcoreCANSpeed()`` (`Java <https://api.ctr-electronics.com/phoenix6/latest/java/com/ctre/phoenix6/CANBus.html#setSystemcoreCANSpeed(org.wpilib.hardware.bus.CANPort,com.ctre.phoenix6.CANBus.CANSpeed)>`__, `C++ <https://api.ctr-electronics.com/phoenix6/latest/cpp/classctre_1_1phoenix6_1_1_c_a_n_bus.html#a9c5118444424f3e3ed9a5e4a0b781747>`__, `Python <https://api.ctr-electronics.com/phoenix6/latest/python/autoapi/phoenix6/canbus/index.html#phoenix6.canbus.CANBus.set_systemcore_can_speed>`__). This API **must** be called before any device initialization.

.. danger:: For users using features that require CAN FD on the S2 port or taking advantage of the increase in bandwidth, we recommend having a CANivore® readily available. This allows the CAN bus to be transferred over in the event that something goes wrong with the experimental CAN FD support.

.. code-block:: java

   private final StatusCode canSpeedStatus = CANBus.setSystemcoreCANSpeed(
      CANPort.CAN_S2, CANSpeed.CANFD_CTRE
   );
   private final CANBus canbus = new CANBus(CANPort.CAN_S2);
   // Construct devices here

Dynamic Current Limits
^^^^^^^^^^^^^^^^^^^^^^

Our most popular feature request from 2026 was the ability to change current limits dynamically on the fly without a blocking or expensive configuration request. This is now possible using the ``FDCurrentLimits`` parameter (`Java <https://api.ctr-electronics.com/phoenix6/latest/java/com/ctre/phoenix6/controls/params/FDCurrentLimitsParams.html>`__, `C++ <https://api.ctr-electronics.com/phoenix6/latest/cpp/structctre_1_1phoenix6_1_1controls_1_1params_1_1_f_d_current_limits_params.html>`__, `Python <https://api.ctr-electronics.com/phoenix6/latest/python/autoapi/phoenix6/controls/params/index.html#phoenix6.controls.params.FDCurrentLimitsParams>`__) in all supported control requests. This feature requires CTRE **CAN FD** and Phoenix Pro.

.. code-block:: java

   m_motor.setControl(
      m_request.withFDCurrentLimits(
         m_request.FDCurrentLimits
            // Enable overriding supply current limits with these dynamic current limits
            .withEnableDynamicSupplyCurrentLimit(true)
            // Enable supply current limiting
            .withSupplyCurrentLimitEnable(true)
            // Specify a 40A current limit
            .withSupplyCurrentLimit(Amps.of(40))
      )
   );

Alerts
^^^^^^

Phoenix 6 now reports common problems as persistent alerts, which show up in the Driver Station and compatible NetworkTables dashboards. Firmware/API version mismatches, CANivore® disconnects, config failures, and Signal Logger disk space warnings are all reported automatically.

The new ``AlertableCollection`` API lets users group alerts by mechanism. Any type implementing ``PhoenixAlertable``, including all devices and status signals, can be registered with a collection. Devices report ``hasReset()``, ``isConnected()``, and several critical fault conditions, while status signals report ``getStatus()``. Custom alerts can be added to the same collection.

.. code-block:: java

   private final CANBus canbus = new CANBus(CANPort.CAN_S2);
   private final TalonFX leader = new TalonFX(20, canbus);
   private final TalonFX follower = new TalonFX(21, canbus);
   private final CANcoder encoder = new CANcoder(22, canbus);

   /* alerts for all the devices on the elevator */
   private final AlertableCollection elevatorAlerts = new AlertableCollection("Elevator")
      .withAlertable(leader)
      .withAlertable(follower)
      .withAlertable(encoder)
      .withAlert("Overheating", PhoenixAlert.Level.Medium,
         () -> leader.getDeviceTemp().getValueAsDouble() > 80
            ? AlertInfo.active()
            : AlertInfo.inactive(),
         "The elevator leader motor is overheating."
      );

   @Override
   public void periodic() {
      elevatorAlerts.report();
   }

Mechanisms generated by Tuner X now include an ``AlertableCollection`` for their devices out of the box.

Logging & Replay Improvements
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

All CAN buses are now logged to a **single hoot log**, and Hoot Replay replays every CAN bus present in that log. This makes it much easier to manage logs on robots that use more than one CAN bus.

``HootTelemetryBackend`` has been added to integrate the ``SignalLogger`` with the new WPILib ``Telemetry`` API. In Java, this replaces ``HootEpilogueBackend``.

Driver Station data is now logged and replayed through ``HootAutoReplay`` using ``withDriverStationReplay()`` and ``withMatchInfoReplay()``. This is required for Hoot Replay to automatically enable the robot.

.. code-block:: java

   public class Robot extends TimedRobot {
      /* construct HootReplay before any devices to replay a log */
      private final HootReplay replay = new HootReplay("./logs/example.hoot");

      /* log and replay timestamp and Driver Station data */
      private final HootAutoReplay timeAndDSReplay = new HootAutoReplay()
         .withTimestampReplay()
         .withDriverStationReplay()
         .withJoystickReplay();

      public Robot() {
         addPeriodic(timeAndDSReplay::update, DEFAULT_PERIOD, -0.001);
      }
   }

Take a look at the :doc:`hoot replay </docs/api-reference/api-usage/hoot-replay>` documentation for more information on integrating hoot replay into your robot program.

Improvements to Swerve
^^^^^^^^^^^^^^^^^^^^^^

Pigeon® 3.0 support has been added to the swerve API. As a result, ``SwerveDrivetrainConstants`` and ``SwerveDrivetrain`` (and C++ ``SimSwerveDrivetrain``) are now both generic over the Pigeon® type (``Pigeon2Configuration``/``Pigeon3Configuration`` and ``Pigeon2``/``Pigeon3``, respectively).

Swerve has also seen a few quality of life improvements:

- Swerve simulation now supports simulating using Kraken X44 devices.
- ``SwerveDriveState`` now supports WPILib Structs, so the entire drivetrain state can be logged with a single call to ``SignalLogger.writeStruct()``.
- Added ``SwerveRequest.Coast`` to coast the drive motors. The steer motors will apply their configured neutral mode.
- ``LinearPath`` is now a static factory that generates a WPILib ``HolonomicTrajectory`` and supports a non-zero goal velocity. Note that ``LinearPath`` does not ensure that both the translational and the rotational profile end at the same time, so it is still recommended that the goal velocity is left 0.
- ``WheelForceCalculator.calculate()`` now takes a WPILib ``ChassisAccelerations`` object.
- ``PhoenixPIDController`` has been updated to better match the latest WPILib ``PIDController``.
- C++: Added ``using`` declarations in ``SwerveDrivetrain`` and ``SwerveModule`` so template parameters no longer need to be repeated.

Performance & Language Improvements
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

The performance of all Java APIs that call into native code has been improved by as much as 40%, and all languages now have full support for unicode characters.

.. dropdown:: Miscellaneous Changes

   - Added an API for Pigeon® 3.0. The ``CommonPigeon`` hardware trait can be used to implement code generic over the Pigeon® type.
   - ``Pigeon*``: Added ``getQuaternion()`` to get the orientation of the Pigeon® as a WPILib ``Quaternion``.
   - Simulation: Added support for simulating devices on multiple CAN buses. This requires that all devices on the same CAN bus are constructed using the same CAN bus string. Additionally, the CAN bus strings ``""`` and ``"*"`` are treated as unique CAN buses in simulation.
   - Added ``getIsConnectedChecker()`` to all devices, which returns a thread-safe lambda to check whether the device is connected.
   - Devices now implement a default ``toString()``.
   - Added the ``IsDeviceCANGood`` and ``IsSeasonPassLicensed`` status signals to all devices. ``IsDeviceCANGood`` reports the state of the CAN bus as seen by the device, which can help diagnose wiring issues or duplicate device IDs.
   - Non-FRC: The C++ units library has moved to the ``wpi/units`` folder and the ``wpi::units`` namespace. Additionally, the units headers now use the ``.hpp`` extension.

Talon FX®/Talon FXS® Improvements
---------------------------------

IntegrAdapt™
^^^^^^^^^^^^

Talon FX® and Talon FXS® now support **IntegrAdapt™**, a Phoenix Pro feature that significantly improves the response of a mechanism to sudden changes in load. When a mechanism is using kI, IntegrAdapt™ rapidly adapts the integral term to the new load. This minimizes overshoot and undershoot, allowing the mechanism to return to its target much faster.

.. image:: images/integradapt-demo-plot.png
   :width: 500
   :alt: Demonstrated improvement from enabling IntegrAdapt

IntegrAdapt™ is enabled per slot using the ``IntegrAdaptScalar`` and ``IntegrAdaptRampTime`` configs. The scalar sets the maximum strength of IntegrAdapt™ (from 0.0 to 1.0), and the ramp time sets how quickly it ramps up to that strength (from 0.0 to 1.0 seconds). Both configs must be nonzero to enable IntegrAdapt™. We recommend tuning them only after all other gains have been tuned.

.. code-block:: java

   var slot0Configs = new Slot0Configs()
      .withKS(0.1)
      .withKV(0.12)
      .withKP(4.8)
      .withKI(2)
      .withKD(0.1)
      /* run IntegrAdapt at half strength, ramping up over 10 ms */
      .withIntegrAdaptScalar(0.5)
      .withIntegrAdaptRampTime(Seconds.of(0.010));

   m_talonFX.getConfigurator().apply(slot0Configs);

Follower Improvements
^^^^^^^^^^^^^^^^^^^^^

A new ``Fault_FollowerMissingLeader`` fault has been added to Talon FX® and Talon FXS®. This fault is asserted when a follower cannot find its leader on the CAN bus, or when the leader's output status signal has been disabled. This makes it much easier to catch misconfigured follower setups. This fault is included in the ``PhoenixAlertable`` implementation for these devices.

Phoenix Tuner X
---------------

Tuner has seen a number of new feature additions, bug fixes, and general improvements.

Connecting to Systemcore
^^^^^^^^^^^^^^^^^^^^^^^^

Tuner X now supports the 2027 Systemcore, including updated default SSH credentials, robot address and logging folder. When connected to a Systemcore running a Phoenix 6 robot program, all Systemcore CAN buses are enumerated automatically. Scanning the Motioncore CAN buses can be enabled in Settings.

Phoenix Tuner Bare Essentials
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

.. image:: images/tuner-bare-essentials.png
   :alt: Picture of the Phoenix Tuner Bare Essentials web page listing devices on multiple CAN buses

The Phoenix diagnostic server now hosts **Phoenix Tuner Bare Essentials**, a lightweight web page for basic device management. This page is intended for users who are unable to install Tuner X. Navigate to ``http://<robot address>:1250/tuner`` in any web browser while a Phoenix 6 robot program or the Temporary Diagnostic Server is running.

Phoenix Tuner Bare Essentials supports listing and blinking CAN devices, changing device IDs and names, viewing and copying Self Tests, and updating device firmware from a release zip. For other features such as device control, swerve generation, and plotting, use Phoenix Tuner X instead.

Experimental Linux Release
^^^^^^^^^^^^^^^^^^^^^^^^^^

.. danger:: This is provided as-is and no support will be given. We are making this available as an experiment to determine customer demand and stability across the wide ecosystem that is Linux.

An experimental build of Tuner X is available for testing `here <https://github.com/CrossTheRoadElec/linux-tuner-experimental>`__. Please see the README of the GitHub repository for additional information.

Faster and Smaller
^^^^^^^^^^^^^^^^^^

.. image:: images/tuner-device-grid.png
   :alt: Picture of the reworked Device List data grid with resized columns, sorted by CAN bus

We've spent a lot of time improving the performance of Tuner X.

- Startup time is significantly faster on Windows, macOS and iOS. On Windows, Tuner X launches about 53% faster and is ready to use about 33% faster.
- The installed size of Tuner X has been reduced by roughly half on Windows, macOS and iOS.
- The data grid on the Device List and Tuner History pages has been reworked and is significantly faster. Columns can now be resized, dragged to reorder and sorted by clicking the column header.
- The layout of Tuner X has been significantly improved on small and high DPI displays.

Log Analyzer
^^^^^^^^^^^^

.. image:: images/tuner-log-analyzer.png
   :alt: Picture of plotting the elements of a logged double array in the Log Analyzer

The Log Analyzer page is now feature complete. 2027 adds Tuner X support for viewing hoot logs that contain WPILib Structs, Protobufs, strings, arrays, and its combinations.

Project Generation
^^^^^^^^^^^^^^^^^^

The Elevator Generator can now generate an example subsystem directly into a robot project, and the Swerve Project Generator can now generate a complete example robot project. All generated mechanisms have been updated for 2027 and include alerts for their devices.

The Swerve Generator now has an improved generation flow to allow users to generate a project, creating the folder in the process.

.. image:: images/tuner-generate-project.png
   :alt: Picture of the Generate Example Project dialog with the option to create a new folder

Additionally, all project generators now support Java Commands v3, including ``OpMode`` support for generated swerve projects using Commands v3. This is available as a separate "Java Commands v3" language selection in Tuner X, or ``java-cmd3`` in ``corvus``. Java Commands v2 remains supported through the "Java" option in Tuner X, or ``java`` in ``corvus``.

Miscellaneous Improvements
^^^^^^^^^^^^^^^^^^^^^^^^^^

.. image:: images/tuner-update-frequency.png
   :alt: Picture of the Configure Update Frequency option when right-clicking a signal in the Plotter

There have been a large number of smaller enhancements throughout Tuner X.

- Added the option to configure a signal's update frequency in the Plotter. Right-click a signal in the signal list and select :guilabel:`Configure Update Frequency`.
- Added the ability to copy the latest value of a plotted signal to the clipboard. Signal groups are copied as tab-separated values for easy pasting into spreadsheets.
- Control request sliders in Signal & Control now use control-specific default ranges, which can be expanded up to the hard minimum and maximum.
- The CHRP Generator now uses ``passerine``, our rewritten CLI that converts MIDI to CHRP, and has an improved process for selecting the MIDI input and CHRP output.
- Added a button to the top of the Settings page to open the Diagnostic Log on Windows and macOS, along with significant performance improvements to the Diagnostic Log.
- Self Tests now include the CAN bus speed reported by the device.

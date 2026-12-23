Open-Loop Quickstart
====================

The below example showcases controlling a four-motor drivetrain.

Declaring Motor Controllers
---------------------------

The ``TalonFX`` motor controller constructor (`Java <https://api.ctr-electronics.com/phoenix6/stable/java/com/ctre/phoenix6/hardware/TalonFX.html>`__, `C++ <https://api.ctr-electronics.com/phoenix6/stable/cpp/classctre_1_1phoenix6_1_1hardware_1_1_talon_f_x.html>`__, `Python <https://api.ctr-electronics.com/phoenix6/stable/python/autoapi/phoenix6/hardware/talon_fx/index.html>`__) requires a **device ID** (int) and a **CAN bus** (``CANBus``).

.. note:: The native Systemcore CAN buses can be selected using the WPILib ``CANPort`` enum. A ``CANBus`` constructed with an empty string selects ``CANPort.CAN_S2`` on the Systemcore. See :doc:`/docs/canivore/canivore-api` for more information.

.. tab-set::

   .. tab-item:: Java
      :sync: Java

      .. code-block:: java

         public class Robot extends TimedRobot {
            private static final CANBus kCANBus = new CANBus("canivore");

            private final TalonFX m_leftLeader = new TalonFX(0, kCANBus);
            private final TalonFX m_rightLeader = new TalonFX(1, kCANBus);
            private final TalonFX m_leftFollower = new TalonFX(2, kCANBus);
            private final TalonFX m_rightFollower = new TalonFX(3, kCANBus);
         }

   .. tab-item:: C++ (Header)
      :sync: C++

      .. code-block:: cpp

         class Robot : public frc::TimedRobot {
         private:
            static constexpr ctre::phoenix6::CANBus kCANBus{"canivore"};

            ctre::phoenix6::hardware::TalonFX m_leftLeader{0, kCANBus};
            ctre::phoenix6::hardware::TalonFX m_rightLeader{1, kCANBus};
            ctre::phoenix6::hardware::TalonFX m_leftFollower{2, kCANBus};
            ctre::phoenix6::hardware::TalonFX m_rightFollower{3, kCANBus};
         }

Configure Followers & Inverts
-----------------------------

In a traditional robot drivetrain, there are two motors attached to each horizontal side of the drivetrain. This setup *typically* (unless mechanically inverted) causes the right side to rotate in an opposite direction when given the same voltage.

.. image:: images/am-14u4_inverts.png
   :width: 70%
   :alt: Image showing that left train is 1.0 CW and left side is 1.0 CCW

.. tab-set::

   .. tab-item:: Java
      :sync: Java

      .. code-block:: java

         public Robot() {
            // start with factory-default configs
            var configs = new TalonFXConfiguration();

            // The left motor is CCW+
            configs.MotorOutput.Inverted = InvertedValue.CounterClockwise_Positive;
            m_leftLeader.getConfigurator().apply(configs);

            // The right motor is CW+
            configs.MotorOutput.Inverted = InvertedValue.Clockwise_Positive;
            m_rightLeader.getConfigurator().apply(configs);

            // Ensure our followers are following their respective leader
            m_leftFollower.setControl(new Follower(m_leftLeader.getDeviceID(), MotorAlignmentValue.Aligned));
            m_rightFollower.setControl(new Follower(m_rightLeader.getDeviceID(), MotorAlignmentValue.Aligned));
         }

   .. tab-item:: C++ (Source)
      :sync: C++

      .. code-block:: cpp

         #include "Robot.h"

         using namespace ctre::phoenix6;

         Robot::Robot() {
            // start with factory-default configs
            configs::TalonFXConfiguration configs{};

            // The left motor is CCW+
            configs.MotorOutput.Inverted = signals::InvertedValue::CounterClockwise_Positive;
            m_leftLeader.GetConfigurator().Apply(configs);

            // The right motor is CW+
            configs.MotorOutput.Inverted = signals::InvertedValue::Clockwise_Positive;
            m_rightLeader.GetConfigurator().Apply(configs);

            // Ensure the followers are following their respective leader
            m_leftFollower.SetControl(controls::Follower{m_leftLeader.GetDeviceID(), false});
            m_rightFollower.SetControl(controls::Follower{m_rightLeader.GetDeviceID(), false});
         }

Full Example
------------

.. tab-set::

   .. tab-item:: Java
      :sync: Java

      .. code-block:: java

         public class Robot extends TimedRobot {
            private static final CANBus kCANBus = new CANBus("canivore");

            private final TalonFX m_leftLeader = new TalonFX(0, kCANBus);
            private final TalonFX m_rightLeader = new TalonFX(1, kCANBus);
            private final TalonFX m_leftFollower = new TalonFX(2, kCANBus);
            private final TalonFX m_rightFollower = new TalonFX(3, kCANBus);

            private final DutyCycleOut m_leftOut = new DutyCycleOut(0);
            private final DutyCycleOut m_rightOut = new DutyCycleOut(0);

            private final XboxController m_driverJoy = new XboxController(0);

            public Robot() {
               // start with factory-default configs
               var configs = new TalonFXConfiguration();

               // The left motor is CCW+
               configs.MotorOutput.Inverted = InvertedValue.CounterClockwise_Positive;
               m_leftLeader.getConfigurator().apply(configs);

               // The right motor is CW+
               configs.MotorOutput.Inverted = InvertedValue.Clockwise_Positive;
               m_rightLeader.getConfigurator().apply(configs);

               // Ensure our followers are following their respective leader
               m_leftFollower.setControl(new Follower(m_leftLeader.getDeviceID(), MotorAlignmentValue.Aligned));
               m_rightFollower.setControl(new Follower(m_rightLeader.getDeviceID(), MotorAlignmentValue.Aligned));
            }

            @Override
            public void teleopPeriodic() {
               // retrieve joystick inputs
               var fwd = -m_driverJoy.getLeftY();
               var rot = m_driverJoy.getRightX();

               // modify control requests
               m_leftOut.Output = fwd + rot;
               m_rightOut.Output = fwd - rot;

               // send control requests
               m_leftLeader.setControl(m_leftOut);
               m_rightLeader.setControl(m_rightOut);
            }
         }

   .. tab-item:: C++ (Source)
      :sync: C++

      .. code-block:: cpp

         #include "Robot.h"

         using namespace ctre::phoenix6;

         Robot::Robot() {
            // start with factory-default configs
            configs::TalonFXConfiguration configs{};

            // The left motor is CCW+
            configs.MotorOutput.Inverted = signals::InvertedValue::CounterClockwise_Positive;
            m_leftLeader.GetConfigurator().Apply(configs);

            // The right motor is CW+
            configs.MotorOutput.Inverted = signals::InvertedValue::Clockwise_Positive;
            m_rightLeader.GetConfigurator().Apply(configs);

            // Ensure the followers are following their respective leader
            m_leftFollower.SetControl(controls::Follower{m_leftLeader.GetDeviceID(), false});
            m_rightFollower.SetControl(controls::Follower{m_rightLeader.GetDeviceID(), false});
         }

         void Robot::TeleopPeriodic() {
            // retrieve joystick inputs
            auto fwd = -m_driverJoy.GetLeftY();
            auto rot = m_driverJoy.GetRightX();

            // modify control requests
            m_leftOut.Output = fwd + rot;
            m_rightOut.Output = fwd - rot;

            // send control requests
            m_leftLeader.SetControl(m_leftOut);
            m_rightLeader.SetControl(m_rightOut);
         }

   .. tab-item:: C++ (Header)
      :sync: C++

      .. code-block:: cpp

         private:
            static constexpr ctre::phoenix6::CANBus kCANBus{"canivore"};

            ctre::phoenix6::hardware::TalonFX m_leftLeader{0, kCANBus};
            ctre::phoenix6::hardware::TalonFX m_rightLeader{1, kCANBus};
            ctre::phoenix6::hardware::TalonFX m_leftFollower{2, kCANBus};
            ctre::phoenix6::hardware::TalonFX m_rightFollower{3, kCANBus};

            ctre::phoenix6::controls::DutyCycleOut m_leftOut{0};
            ctre::phoenix6::controls::DutyCycleOut m_rightOut{0};

            frc::XboxController m_driverJoy{0};

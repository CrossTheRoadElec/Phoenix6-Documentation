Installing Phoenix 6 (FRC)
==========================

.. tab-set::

   .. tab-item:: Java/C++

      .. tab-set::

         .. tab-item:: Offline

            1. Download the `Phoenix Offline Installer <https://github.com/CrossTheRoadElec/Phoenix-Releases/releases>`__
            2. Navigate through the installer, ensuring applicable options are selected

            .. image:: images/offline-installer.png
               :width: 70%
               :alt: Showing the installation screen root

            3. Apply the vendordep via WPILib VS Code `Adding Offline Libraries <https://docs.wpilib.org/en/stable/docs/software/vscode-overview/3rd-party-libraries.html#installing-libraries>`__

         .. tab-item:: Online

            Users can install Phoenix without an installer using WPILib's `Vendor Dependencies <https://docs.wpilib.org/en/stable/docs/software/vscode-overview/3rd-party-libraries.html#installing-libraries>`__ functionality in VS Code. This requires the user to have an installation of WPILib on their machine.

            To begin, open WPILib VS Code and click on the WPILib icon in the left sidebar.

            .. image:: images/wpilib-vendordep-location.png
               :width: 450
               :alt: WPILib icon is located in the left sidebar of VS Code

            Then under the :guilabel:`Available Dependencies` dropdown, find :guilabel:`CTRE-Phoenix (v6)` and click :guilabel:`Install` to add the vendordep to the robot project. The vendordep can also be updated from this page by pressing the :guilabel:`To Latest` button.

            Additionally, v5 can safely installed alongside it by installing the :guilabel:`CTRE-Phoenix (v5)` vendordep.

            .. important:: Users utilizing only v5 devices still need the v6 vendordep added to their robot project.

            Alternatively, the Hoot Replay version of the vendordep can be installed using :guilabel:`CTRE-Phoenix Replay (v6)`, as well as the v5 Replay-compatible vendordep using :guilabel:`CTRE-Phoenix (v5) Replay Compatibility`.

            The vendordeps are also available at the following links:

            - Phoenix 6: https://maven.ctr-electronics.com/release/com/ctre/phoenix6/latest/Phoenix6-frc2026-latest.json
            - Phoenix 5: https://maven.ctr-electronics.com/release/com/ctre/phoenix/Phoenix5-frc2026-latest.json
            - Phoenix 6 Replay: https://maven.ctr-electronics.com/release/com/ctre/phoenix6/latest/Phoenix6-replay-frc2026-latest.json
            - Phoniex 5 Replay Compatibility: https://maven.ctr-electronics.com/release/com/ctre/phoenix/Phoenix5-replay-frc2026-latest.json

   .. tab-item:: Python

      First, make sure to `install RobotPy <https://docs.wpilib.org/en/stable/docs/zero-to-robot/step-2/python-setup.html>`__. From there, installation of Phoenix 6 is available through `PyPI <https://pypi.org/project/phoenix6/>`__.

      .. code-block:: bash

         python3 -m pip install phoenix6

Experimental Native Systemcore CAN FD Support
---------------------------------------------

.. danger:: For users using features that require CAN FD on the S2 port or taking advantage of the increase in bandwidth, we recommend having a CANivore® readily available. This allows the CAN bus to be transferred over in the event that something goes wrong with the experimental CAN FD support.

Users must first install our `CAN FD enablement package <https://ctre.download/files/systemcore/ctre-canfd_1.0_systemcoreos_27.1.ipk>`__.

Experimental CAN FD support can then be enabled on the Systemcore S2 CAN port by calling ``CANBus.setSystemcoreCANSpeed()``. This API **must** be called before any device initialization.

.. tab-set::

   .. tab-item:: Java
      :sync: java

      .. code-block:: java

         private final StatusCode canSpeedStatus = CANBus.setSystemcoreCANSpeed(
            CANPort.CAN_S2, CANSpeed.CANFD_CTRE
         );
         private final CANBus canbus = new CANBus(CANPort.CAN_S2);
         // Construct devices here

   .. tab-item:: C++
      :sync: cpp

      .. code-block:: cpp

         ctre::phoenix::StatusCode canSpeedStatus = CANBus::SetSystemcoreCANSpeed(
            wpi::CANPort::CAN_S2, CANSpeed::CANFD_CTRE
         );
         CANBus canbus{wpi::CANPort::CAN_S2};
         // Construct devices here

   .. tab-item:: Python
      :sync: python

      .. code-block:: python

         can_speed_status = CANBus.set_systemcore_can_speed(
            wpi.CANPort.CAN_S2, CANSpeed.CANFD_CTRE
         )
         canbus = CANBus(wpi.CANPort.CAN_S2)
         # Construct devices here

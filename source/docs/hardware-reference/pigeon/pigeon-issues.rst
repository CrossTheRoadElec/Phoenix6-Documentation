Pigeon® 2.0 Troubleshooting
===========================

A functional limitation was discovered in Pigeon® 2.0 devices manufactured in September of 2022. When used on a CANivore® (CAN FD) Bus, the Pigeon® 2.0 may not transmit CAN FD frames correctly. As a result, you may find that all CAN device LEDs go red when the Pigeon® 2.0 is in-circuit and powered.

A firmware fix has been published, to update the firmware of an affected Pigeon® 2.0, one of the below options can be used.

Option 1: Workaround with Tuner X
---------------------------------

.. note:: If you do not see the below option, then Tuner X is likely older than version **2023.1.5.0**.

A new section in Tuner X :guilabel:`Settings` labeled **Pigeon 2 Workaround** has been added. When the :guilabel:`Execute Pigeon 2 workaround` button is pressed, all CANivore® devices will enter a special mode that allows them to see the offending Pigeon® 2.0 devices. This mode is reverted when the CANivore® is power cycled.

.. image:: images/pigeon2-workaround.png
   :width: 70%
   :alt: Pigeon 2 workaround

Once the workaround has been applied, the device will show up in the :guilabel:`Devices` menu and the LED should be alternating green/orange. :ref:`Field-upgrade <docs/tuner/device-details-page:field-upgrade firmware version>` the firmware version and power cycle the CANivore®.

Option 2: Connect to a Systemcore CAN 2.0 Bus
---------------------------------------------

Connect the Pigeon® 2.0 to a native Systemcore CAN bus configured for CAN 2.0 and :ref:`field-upgrade <docs/tuner/device-details-page:field-upgrade firmware version>` the firmware version.

.. note:: We recommend power cycling the Pigeon® 2.0 after moving CAN bus leads from CANivore® to a Systemcore CAN bus to ensure a clean transition.

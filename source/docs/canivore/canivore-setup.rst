CANivore® Setup
===============

Installing for Systemcore
-------------------------

The Systemcore requires the ``canivore-usb`` package to be installed before a CANivore® can be used.

1. Download the `canivore-usb package for Systemcore <https://ctre.download/files/systemcore/canivore-usb_1.18_systemcoreos_27.1.ipk>`__.
2. Navigate to the Systemcore web interface at ``http://robot.local``.
3. Click the :guilabel:`Add Package` card.
4. Select the downloaded ``.ipk`` file and install the package.

Installing for Linux (non-FRC)
------------------------------

See :ref:`docs/installation/installation-nonfrc:canivore® installation` for information on setting up your Linux system for use with a CANivore®.

Viewing Attached CANivore® Devices
----------------------------------

Attached CANivore® devices can be viewed in Phoenix Tuner X by selecting the :guilabel:`CANivores` page from the left-hand sidebar. You can specify the target system in the :guilabel:`Target IP or Team #` text box.

.. image:: images/canivore-page.png
   :width: 70%
   :alt: Showing where the CANivores page is in the left-hand sidebar

.. note:: The Phoenix Diagnostic Server must be running on the target system to use the :guilabel:`CANivores` page.

.. tip:: If you are connecting to CANivore® devices on your local Windows machine, you can enable the "CANivore USB" toggle and set the target IP to ``localhost``. This runs a diagnostic server within Tuner X so you do not need to run a robot project to communicate with CANivore® devices.

Field Upgrading CANivore®
-------------------------

A CANivore® can be field updated using :doc:`Phoenix Tuner X </docs/tuner/index>`.

Click or tap on the listed CANivore® card to open the device details page. The CANivore® can then be field upgraded via the dropdown or by manually selected a file:

.. image:: images/canivore-field-upgrade.png
   :width: 70%
   :alt: Showcases the CANivore popup and the field upgrade functionality

Phoenix Tuner X also allows the user to batch field upgrade CANivore® devices from the list of devices in the same manner as :ref:`batch field upgrading devices <docs/tuner/device-list:batch field upgrade>`.

Renaming CANivore®
------------------

CANivore® can be given a custom name for use within a robot program. This can be configured through Phoenix Tuner X on the specified device card.

.. image:: images/setting-canivore-name.png
   :width: 70%
   :alt: Setting CANivore name

DS.Iridium9603.Uxs.Vehicle README
=================================

Overview
--------

DS.Iridium9603.Uxs.Vehicle is a companion-computer subsystem that provides
bidirectional MAVLink communication with DS.Iridium9603.Uxs.Control over
an Iridium Short Burst Data (SBD) datalink.

DS.Iridium9603.Uxs.Vehicle enables bidirectional MAVLink communication
between ArduPilot and QGroundControl using RockBLOCK9603-to-RockBLOCK9603
direct messaging.

-------------------------------------------------------------------------------

Features
--------

- Bidirectional MAVLink communication.
- Iridium Short Burst Data (SBD) communication.
- Automatic message retransmission.
- Telemetry logging.

-------------------------------------------------------------------------------

Communication Flow
------------------

    ArduPilot
        |
        v
    DS.Iridium9603.Uxs.Vehicle
        |
        v
    Iridium Short Burst Data (SBD)
        |
        v
    DS.Iridium9603.Uxs.Control
        |
        v
    QGroundControl

Communication is bidirectional. ArduPilot transmits MAVLink messages to
QGroundControl, while QGroundControl sends MAVLink commands to ArduPilot.

-------------------------------------------------------------------------------

Documentation
-------------

Additional documentation is available in the following files:

- Architecture.md

-------------------------------------------------------------------------------

License
-------

Proprietary software.

All rights reserved.
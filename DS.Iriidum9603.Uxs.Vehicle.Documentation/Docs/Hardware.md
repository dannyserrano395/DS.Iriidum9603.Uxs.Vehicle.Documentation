Uxs.Vehicle Hardware
====================

Overview
--------

This document describes the hardware configuration of the 
vehicle that runs the Uxs.Vehicle subsystem.

-------------------------------------------------------------------------------

Hardware Schematic
------------------

                     +--------------------------+
                     |  MaxAmps 6S 2000mAh LiPo |
                     +------------+-------------+
                                  |
                                 XT60
                                  |
                                  v
                     +--------------------------+
                     |   ARK PAB Power Module   |
                     +------------+-------------+
                                  |
              +-------------------+-------------------+
              |                                       |
          XT60 / VBAT                            5.2V / I2C
              |                                       |
              v                                       v
    +-------------------+                   +-------------------+
    | ARK 4IN1 ESC CONS |                   |   ARK Just a Pi   |
    +---------+---------+                   +---------+---------+
              |                                       |
              |                                       v
              |                             +-------------------+
              |                             |   Raspberry Pi    |
              |                             | Compute Module 5  |
              |                             +---------+---------+
              |                                       |
              |                            +----------+----------+
              |                            |                     |
              |                          UART2              UART3 / 5V
              |                            |                     |
              |                            |                     v
              |                            |            +----------------+
              |                            |            | RockBLOCK 9603 |
              |                            |            +----------------+
              |                            |
       +------+------------+               |
       |                   |               |
      MR30            DShot / VBAT         |
       |                   |               |
       v                   v               v
    +------------+      +--------------------+
    | 4 x UM2807 |      |      ARK FPV       |
    |   1300KV   |      | Flight Controller  |
    |   Motors   |      +---------+----------+
    +-----+------+                |
                             DroneCAN / 5V
                                  |
                                  v
                        +--------------------+
                        |   ARK TESEO GPS    |
                        +--------------------+

-------------------------------------------------------------------------------

MaxAmps 6S 2000mAh LiPo
----------------------

The MaxAmps 6S 2000mAh LiPo battery provides electrical power to the
vehicle.

The battery provides a nominal voltage of 22.2V and a fully charged
voltage of 25.2V.

Connections include:

- ARK PAB Power Module through an XT60 connector.

-------------------------------------------------------------------------------

ARK PAB Power Module
--------------------

The ARK PAB Power Module provides power distribution, voltage
regulation, and battery monitoring.

Connections include:

- MaxAmps 6S 2000mAh LiPo through the XT60 battery input.
- ARK 4IN1 ESC CONS through the XT60 battery output.
- ARK Just a Pi through the 6-pin Molex CLIK-Mate connector.

The XT60 battery output supplies unregulated battery voltage.

The 6-pin Molex CLIK-Mate connector supplies regulated 5.2V power
at up to 6A and provides an I2C interface for battery voltage and
current monitoring.

-------------------------------------------------------------------------------

ARK 4IN1 ESC CONS
----------------

The ARK 4IN1 ESC CONS provides independent control of four brushless
motors.

Connections include:

- ARK PAB Power Module through an XT60 cable assembly.
- ARK FPV Flight Controller through the 8-pin JST-SH flight controller
  connector.
- Four Unusual Machines UM2807 1300KV motors through MR30 connectors.

The battery power cables are secured to the electronic speed controller
using M2.5 threaded terminals.

-------------------------------------------------------------------------------

ARK FPV Flight Controller
-------------------------

The ARK FPV Flight Controller implements the vehicle autopilot.

Connections include:

- ARK 4IN1 ESC CONS through the PWM UART4 connector.
- ARK Just a Pi through the TELEM connector.
- ARK TESEO GPS through the CAN connector.

The flight controller receives battery voltage through the PWM UART4
connector and regulates its own operating voltages.

The flight controller communicates with the electronic speed controller
using the DShot protocol.

-------------------------------------------------------------------------------

ARK Just a Pi
-------------

The ARK Just a Pi is the carrier board for the Raspberry Pi Compute
Module 5. Together, these components implement the companion computer.

The Raspberry Pi Compute Module 5 is installed directly onto the
ARK Just a Pi carrier board through its board-to-board connectors.

Connections include:

- ARK PAB Power Module through the 6-pin Molex CLIK-Mate connector.
- ARK FPV Flight Controller through the UART2 connector.
- RockBLOCK 9603 through the UART3 connector.

The 6-pin Molex CLIK-Mate connector receives regulated 5.2V power
from the ARK PAB Power Module and provides an I2C interface for
battery voltage and current monitoring.

The UART2 connector provides the serial interface used for MAVLink
communication with the flight controller.

The UART3 connector provides the serial interface and 5V power used
by the RockBLOCK 9603.

-------------------------------------------------------------------------------

Unusual Machines UM2807 1300KV Motors
------------------------------------

Four Unusual Machines UM2807 1300KV brushless motors provide propulsion
for the vehicle.

Connections include:

- ARK 4IN1 ESC CONS through MR30 connectors.
- Master Airscrew 6 x 3.2 propellers through mechanical connections.

Each motor is mounted to the 3DR Quad Zero airframe.

-------------------------------------------------------------------------------

ARK TESEO GPS
-------------

The ARK TESEO GPS provides satellite-based positioning information
to the flight controller.

Connections include:

- ARK FPV Flight Controller through the CAN connector.

The CAN connector provides 5V power and communication using the
DroneCAN protocol.

-------------------------------------------------------------------------------

RockBLOCK 9603
--------------

The RockBLOCK 9603 provides access to the Iridium satellite network.

Connections include:

- ARK Just a Pi through the UART3 connector.

The UART3 connector provides serial communication and 5V power to
the RockBLOCK 9603.

The Uxs.Vehicle subsystem communicates with the RockBLOCK 9603
through the Iridium9603 subsystem.

-------------------------------------------------------------------------------

Power Distribution
------------------

The ARK PAB Power Module receives battery voltage from the MaxAmps
6S 2000mAh LiPo battery.

The power module provides two power outputs:

- Unregulated battery voltage through the XT60 battery output.
- Regulated 5.2V power through the 6-pin Molex CLIK-Mate connector.

Unregulated battery voltage is supplied to the ARK 4IN1 ESC CONS.

The electronic speed controller supplies battery voltage to the
ARK FPV Flight Controller through the PWM UART4 connector.

Regulated 5.2V power is supplied to the ARK Just a Pi.

The ARK Just a Pi supplies power to the Raspberry Pi Compute Module 5
and the RockBLOCK 9603.

The ARK FPV Flight Controller supplies 5V power to the ARK TESEO GPS
through the CAN connector.
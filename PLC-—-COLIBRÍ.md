# Documentation

- https://projets.lam.fr/projects/svom-colibri/wiki/PLC

# Modes

The relevant flags are these:

- rawmode = field 50 of response A
- requested park = NOT byte 84 of response B
- requested close = NOT byte 85 of response B

We normally leave switch on the PLC in REMOTE mode and use the switch on the telescope cabinet to move to local.

We then have:

- mode = "off"
  - rawmode = OFF OR rawmode = WAIT_OFF
  - The PLC is switched to off.
- mode = "local" 
  - rawmode = MANU OR rawmode = WAIT_MANU
  - The PLC is switched to local.
- mode = "waiting for telescope to be switched to remote"
  - rawmode = WAIT_AUTO
  - The telescope is switched to off or local.
- mode = "waiting for local confirmation"
  - rawmode = WAIT_ACK
  - The PLC is waiting for an local acknowledgement (i.e., pressing the button outside the doors).
- mode = "may open"
  - rawmode = AUTO
  - The telescope can be operated and opened without restriction by the PLC.
- mode = "must close"
  - rawmode = AUTO_PARK AND NOT requested park AND NOT requested close
  - The telescope can be operated, but it must close within two minutes. At the end of this, the PLC will close and park using the hardware controls.
- mode = "must not operate"
  - rawmode = AUTO_PARK AND (requested park OR requested close)
  - The telescope cannot be operated. It has been parked and closed using the hardware controls.
- mode = "intrustion detected"
  - rawmode = AUTO_INTRUSION
  - The intrusion system has been triggered. This generates an emergency stop that needs to be cleared locally.

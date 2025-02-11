# Documentation

- https://projets.lam.fr/projects/svom-colibri/wiki/PLC

# Opening and Closing

The relevant flags are these:

- rawmode = field 50 of response A
- requested park = NOT byte 84 of response B
- requested close = NOT byte 85 of response B

Then:

- The telescope

- The telescope can be operated and opened without restriction by the PLC if:
  - rawmode = AUTO
- The telescope can be operated but must close if:
  - rawmode = AUTO_PARK AND NOT requested park AND NOT requested close
- The telescope cannot be operated if:
  - rawmode = AUTO_PARK AND (requested park OR requested close)

- rawmode = AUTO_PARK and requested park not set
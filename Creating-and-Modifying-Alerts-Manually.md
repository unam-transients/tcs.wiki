It can sometimes be necessary to create or modify an alert manually. The most convenient way to do this is from the alerts page on the TCS web site.

# Actions

## Enabling or Disabling Alerts

- Select the alert by pressing the radio button to the left of its name.
- Press on the “Enable” or “Disable” button.

## Modifying an Existing Alert

- Select the alert by pressing the radio button to the left of its name.
- Enter the values you want to change in the “Modify” form.
  - If you enter a position, you must also enter an uncertainty, and vice versa.
- Press on the “Modify” button.

Note:
- If you modify an alert position and give an uncertainty that is *worse* than the current position, your modification will be ignored.

## Creating a New Alert

- Enter the values for your new alert in the “Create” form.
- You must enter all values.
- Press on the “Create” button.

# Values

- Values do not need to be quoted.
- Values of times should be given in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) combined format (e.g., 2025-02-08T11:31:40.345 or 2025-02-08 11:31:40.345).
- Values of α and δ can be given in sexagesimal (e.g., 11:24:35.2) or as decimal degrees *with a d suffix* (e.g., 102.2375d)
- Values of uncertainty can be given as a decimal number *with a d suffix* for degrees (e.g., 3.4d), *with an am suffix* for arcminutes (eg., 3am), or *with an as suffix* for arc seconds (e.g., 1.8as).
- Values for maximum ages can be given as a decimal number *with a d suffix* for days (e.g., 3d), *with an h suffix* for hours (eg., 48h), or *with an m suffix* for minutes (e.g., 360m).
- In the list of filters ([[Alert Filters]]), individual filters are separated by “/”. Thus, “gri” means observe in the very wide <i>gri</i> filter and “g/r/i” means observe in each of the <i>g</i>, <i>r</i>, and <i>i</i> filters. See 
- See [[Alert Priorities]] for discussion of the appropriate priority values.


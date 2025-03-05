# Sources of Alerts

Alerts come from four sources:

1. The gcntan server of TCS has a connection to the NASA GCN/TAN server. It receives the old binary-format notices, interprets Swift, Fermi, LVC, HAWC, and IceCube notices.

2. The SVOM server of TCS has a connection to the SVOM FSC VOEvent server. It receives VOEvent notices for ECL, MXT, and VT.

3. Alerts can be manually created using the form on the alerts page in the web interface. See [[Creating and Modifying Alerts Manually]].

4. Alerts can be manually created by directly writing files in /usr/local/var/tcs/alerts. This is unusual.

# Processing Alerts

Alerts from sources 1 to 3 above are passed to the selector server of TCS. It is responsible for putting alerts into the alert queue.

# Grouping

Alerts are grouped by their event time, which is normally the trigger time. If a new alert has an event time that is within 100 seconds of an existing alert, it is considered an update to the existing alert and not a new alert. 

Alerts are also grouped by the source and source identification number (e.g., all Swift packets with the same Swift trigger number are grouped together). This is necessary because Swift/XRT notices do not contain the trigger time and so must be grouped with their corresponding Swift/BAT alert using the Swift trigger number.

This mechanism allows us to group, for example, Swift/XRT and Swift/VT notices in the same alert as their corresponding Swift/BAT notices and also to group detections of the same GRB by different satellites in the same alert.

# Alert Properties

The alert properties are determined by merging information in all of the notices that are grouped into the same alert. These include:

- The identifier. This is the event time represented as an integer. An event time of 2025-01-29 04:45:09.019 is 20250129T044509. This identifier is used by TCS to refer to alerts and as the block identifier (second level of subdirectory) when images are taken.
- The name.
- The event time.
- The position and uncertainty. For this, the position with the smallest associated uncertainty is used. This allows, for example, a position from a Swift/XRT notice to take precedence over a position from a Swift/BAT notice.
- Priority. This is determined using a complex algorithm described below.
- The filters to be used to observe the target. See [[Alert Filters]].
- Whether the alert is preliminary or not. Preliminary alerts are those whose contributing notices are all preliminary (e.g., svomeclairspreliminary, svomgrmpreliminary, and lvcpreliminary). If any contributing notice is not preliminary, the alert is not preliminary. The idea here is to allow the telescope to start observing a preliminary alert immediately, but to stop after a short time if another notice does not confirm the alert.
- Whether the alert is enabled or not.


Some of these properties can be changed manually.  See [[Creating and Modifying Alerts Manually]].

# Alert Priorities Levels

Alert priority levels run from 0 to 10, with priority level 0 being the highest priority and priority level 10 being the lowest priority. The priority can be determined in one of two ways:

- If a fixed priority is set for an alert, the last fixed priority is used. Fixed priorities are set using the web interface.

- If no fixed priority has been set, the priority is determined using information from the notices. See [[Alert Priorities]].

# Selectable and Unselectable Alerts

In order to be potentially selectable, an alert must:

- Be enabled
- Have an age (delay since the event time) that is smaller than the maximum allowed age.
- Have an uncertainty that is smaller than the maximum allowed uncertainty.

These alerts are listed at the top of the alerts page. Unselectable alerts are listed below.

The maximum allowed age and the maximum allowed uncertainty depend on the telescope.

For COATLI they are:
- 1 hour for preliminary alerts
- 1 day for non-preliminary alerts
- 15 arcminutes

For COLIBRÍ they are:
- 1 hour for preliminary alerts
- 2 days for non-preliminary alerts
- 15 arcminutes

For DDOTI they are:
- 1 hours for preliminary alerts
- 2 days for non-preliminary alerts
- 10 degrees

The maximum age can be changed using the “Modify” form on the alerts web page.

In order to be actually selected, an alert must also satisfy constraints on the hour angle, zenith distance, airmass, sky brightness, time since last focused, etc. By default there are no limits on the hour angle, but limits can be imposed using the “Modify” form on the alerts web page.

# Selecting Alerts

The selector makes a list of all alerts and another of all blocks that are selectable and satisfy all of the constraints. It then determines which alert or block to execute as follows:

- if there is an alert with priority 0, execute it.
- if there is a block with priority 0, execute it.
- if there is an alert with priority 1, execute it.
- if there is a block with priority 1, execute it.
- ...
- if there is an alert with priority 10, execute it.
- if there is a block with priority 10, execute it.

If there is more than one alert at a given priority level, the alerts are run in turn.

Normal blocks have priority 10 and so are executed only if there are no alerts.

# Interrupting Observations

When an alert is created or modified, it interrupts the current observations if:

- it is selectable.
- it satisfies all constraints.
- its priority level is equal or less than the alert or block being executed.

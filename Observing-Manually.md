While TCS was designed to be a robotic control system, there are times when it is more convenient to control the components manually. Such circumstances include diagnosing faults or testing new components. Therefore, TCS has a command-line interface that exposes almost all of the features of the robotic system.

## Access

You can use the command-line interface on any of the TCS Linux computers (e.g., control, instrument, and platform at COATLI).

## Monitoring

Even when using the command-line interface, we recommend monitoring TCS using the web interface. 

If more detail is required, you can print all of the status of a given server using `tcs request SERVER status`. For example,

    tcs request C0 status
    tcs request target status

Note that angles are uniformly given in radians.

## Starting and Initializing

To restart the servers on the Linux computers, run

    tcs restart

To reboot the Linux computers (and restart the servers when the computers come back up), run

    tcs reboot

Both of these commands make a request to carry out the specific action. The computers will act on that request up to 1 minute later.

After the servers have started, their activity is “started”. In order to prepare them for operation, they need to be initialized. For this, run

    tcs request executor initialize

This will move mechanisms and prepare the telescope for operations.

## Opening and Closing

To open the telescope for observing, run

    tcs request executor open

To close the telescope after observing, run

    tcs request executor close

## Recovering

To recover from an error, run

    tcs request executor recover

## Telescope Commands

After the telescope has been opened, you can issue commands to carry out common observing tasks.

### Moving to Arbitrary Coordinates

To move to a fixed position, run

    tcs request telescope move COORDINATE0 COORDINATE1 SYSTEM

The SYSTEM parameter can be `equatorial` or `horizontal` or be omitted (in which case it defaults to `equatorial`). 

In the equatorial system, the COORDINATE0 parameter is hour angle and the COORDINATE1 parameter is declination. 

In the horizontal system, the COORDINATE0 parameter is azimuth (measured from north towards the east) and the COORDINATE1 parameter is zenith distance. See below for the representation of angles.

For example, to move to an HA of +3 hours and declination of +0 degrees, use:

    tcs request telescope move +3h +0d

and to move to an azimuth of 90 degrees and zenith distance of 45 degrees, use:

    tcs request telescope move 90d 45d horizontal

### Moving to the Zenith

To move to the zenith, use:

    tcs request telescope movetozenith

### Tracking Equatorial Coordinates

To track equatorial coordinates, use

    tcs request telescope track ALPHA DELTA EQUINOX

The ALPHA, DELTA, and EQUINOX parameters are the right ascension, declination, and equinox of the position. The EQUINOX parameters is assumed to be Julian. See below for the representation of angles.

For example, to track the position 03:11:13.45 +56:22:54.3 J2000, use:

    tcs request telescope track 03:11:13.45 +56:22:54.3 2000

### Tracking Topocentric Coordinates

When you request that the telescope tracks topocentric coordinates, you specify an hour angle and declination, the control system converts these into the equatorial coordinates at that hour angle and declination and then begins to track those equatorial coordinates. This is very useful for tasks like pointing maps.

To track topocentric coordinates, use

    tcs request telescope tracktopocentric HA DELTA

The HA and DELTA, and equinox parameters are the hour angle and declination of the position. See below for the representation of angles.

For example, to track the position that currently has an hour angle of +3 hours and a declination of +45 degrees, use:

    tcs request telescope tracktopocentric +3h +45d

### Tracking Catalog Objects

To track a catalog object, use

    tcs request telescope trackcatalogobject CATALOG NUMBER

The CATALOG parameter can be:

 - `bs` -- the Bright Star Catalog
 - `hip` -- the Hipparcos Catalog
 - `hr` -- the Bright Star Catalog (an alias for \verb|bs|)
 - `ic` -- the Index Catalog
 - `m` -- the Messier Catalog
 - `ngc` -- the NGC Catalog

The NUMBER parameter is the number of the object in the catalog.

For example, to track M82, use:

    tcs request telescope trackcatalogobject m 82

### Offsetting

To offset the telescope from the current position, run

    tcs request telescope offset EASTOFFSET NORTHOFFSET

The EASTOFFSET and NORTHOFFSET parameters are the offsets to the east and north. Offsets are absolute from the last position to which the telescope was requested to move or track. See below for the representation of angles.

For example, to offset the telescope 2 arcmin to the east and 3 arcmin to the south:

    tcs request telescope offset 2am -3am

### Moving the Secondary

To move the secondary, use:

    tcs request secondary move POSITION

The POSITION parameter is a non-negative integer. Its interpretation in physical units depends on the telescope.

For example, to move the secondary to position 25000, use:

    tcs request secondary move 25000

### Correcting

To correct the current pointing model, run

    tcs request telescope correct

This instructs the mount that the instrument is now pointed at the last coordinates the telescope was requested to track and to adjust the pointing model appropriately.

The way in which this is intended to be used is that you start tracking an object, then take images and center it by offsetting. Once the object is centered, you can correct the pointing model.

## Instrument Commands

### Changing Filters

To change the filter use:

   tcs request instrument movefilterwheel FILTER ...

The number of FILTER parameters must be equal to the number of channels. Each FILTER parameter must be filter name (e.g., g, r, i, z, or y) or a slot specifier.

For example, to move the filter wheel to the _r_ filter, use:

    tcs request instrument movefilterwheel r

### Changing Binning

To changing the detector binning, use:

    tcs request instrument setbinning BINNING ...

If there is only one BINNING it applies to all detectors. Otherwise, the number of BINNING parameters must be equal to the number of channels. Each BINNING parameter must be a positive integer.

For example, to set the binning to 2 × 2.

    tcs request instrument setbinning 2

### Changing the Window

To changing the detector window, use:

    tcs request instrument setwindow WINDOW ...

If there is only one WINDOW it applies to all detectors. Otherwise, the number of WINDOW parameters must be equal to the number of channels. Each WINDOW parameter must be the name of a valid window. The names of the windows are written to the log (and so are visible in the web interface) when the detector server starts.

For example, to set the window to the central 1024 × 1024 pixels, use:

    tcs request instrument setwindow 1kx1k

### Exposing

To take an exposure, use:

    tcs request instrument expose TYPE TIME ...
\end{quote}

The TYPE parameter must be one of `object`, `bias`, `dark`, `flat`,`focus`, or `focuswitness`. If there is only one TIME it applies to all detectors. Otherwise, the number of TIME parameters must be equal to the number of channels.

When taken this way, the FITS images are written to `/usr/local/var/tcs/latest/instrument/images` on the computer that runs the detector servers.

For example, to take a 10 second object expose, use:

    tcs request instrument expose object 10

and to take a 60 second dark exposure, use:

    tcs request instrument expose dark 60

### Estimating the FWHM

To estimate the FWHM of the objects in the last image, use:

    tcs request instrument analyze fwhm


The results are shown in the web interface.

## Angles

A value representing an angle may be written as:

- a decimal number (and interpreted as _radians_ not _degrees_);
- a sexagesimal number with colons as separators and no white space;
- a decimal number with a unit suffix (with no intermediate white space):
  - `r` for radians;
  - `h` for hours;
  - `m` for minutes;
  - `s` for seconds;
  - `ad` or “d” for degrees;
  - `am` for arcminutes; and
  - `as` for arcseconds.

For hour angles and right ascensions, sexagesimal notation indicates hours, minutes, and seconds. For all other angles, including offsets, it indicates degrees, arcminutes, and arcseconds.

- `-22.5` means -22.5 _radians:
- `-22.5d` means -22.5 _degrees_
- `-01:30:00` means -1.5 hours or -1.5 degrees, depending on the context
- `0.5r` means 0.5 radians
- `-1.5h` means -1.5 hours
- `5am` means 5 arcminutes
- `+20as` means 20 arcseconds

## Waiting

The requests above are asynchronous. That is, the commands return almost instantly even if the requested action takes significant time.

If you wish to wait for an action to be completed, run

    tcs wait SERVER

For example, to start a 10 second exposure and then wait for it to finish, use:

    tcs request instrument expose 10; tcs wait instrument|

## Example Session

In this example session, the implicit or explicit waits have been omitted.

    tcs restart

    tcs request executor initialize

    tcs request executor open

    tcs request telescope move 90d 45d horizontal
    tcs request instrument movefilterwheel r
    tcs request instrument setwindow 4kx4k
    tcs request instrument expose flat 10
    tcs request instrument expose flat 10
    tcs request instrument expose flat 10

    tcs request telescope trackcatalogobject m 82
    tcs request instrument movefilterwheel r
    tcs request instrument expose object 60
    tcs request telescope offset +1am -1am
    tcs request instrument expose object 60
    tcs request telescope correct

    tcs request telescope trackcatalogobject hip 10345
    tcs request instrument movefilterwheel i
    tcs request instrument setwindow 1kx1k
    tcs request instrument expose object 10
    tcs request instrument analyze fwhm
    tcs request secondary move 25100
    tcs request instrument expose object 10
    tcs request instrument analyze fwhm

    tcs request executor close




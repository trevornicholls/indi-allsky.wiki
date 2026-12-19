# Overview

The Web Status section can be customized using a template and python string format codes.

Information regarding python string formats may be found here:
https://docs.python.org/3/library/string.html#formatspec

Each line of the template is wrapped in `<div></div>` tags and will be rendered as HTML.  HTML tags are allowed in the template.

## Defaults

This is the default template

    Status: {status:s}
    Lat: {latitude:+0.1f}/Long: {longitude:+0.1f}
    Mode: {mode:s}
    Next change: {mode_next_change:s} [{mode_next_change_h:0.1f}h]
    Sun: {sun_alt:0.1f}&deg; {sun_dir:s}
    Moon: {moon_alt:0.1f}&deg; {moon_dir:s}
    Rise: {moon_next_rise:s} [{moon_next_rise_h:0.1f}h]
    Set: {moon_next_set:s} [{moon_next_set_h:0.1f}h]
    Phase: {moon_phase_str:s} <span data-bs-toggle="tooltip" data-bs-placement="right" title="{moon_phase:0.0f}%">{moon_glyph:s}</span>
    Smoke: {smoke_rating:s} {smoke_rating_status}
    Kp-index: {kpindex:0.2f} {kpindex_rating:s} {kpindex_trend:s}
    Bt: {aurora_mag_bt:0.1f}nT/Bz: {aurora_mag_gsm_bz:+0.1f}/NH: {aurora_n_hemi_gw:d}GW
    Aurora: {ovation_max:d}% {aurora_data_status:s}

## Variables

| Name           | Type         | Add Date   | Info |
| -------------- | ------------ | ---------- | ---- |
| status         | str          |            | Status of indi-allsky |
| latitude       | float        |            | Latitude |
| longitude      | float        |            | Longitude |
| elevation      | int          |            | Elevation |
| sidereal\_time  | str          |            | Local Sidereal time |
| mode           | str          |            | Mode (Day/Night) |
| mode\_next\_change   | str      | Jan 2025   | Next mode change |
| mode\_next\_change\_h | float    | Jan 2025   | Next mode change (hours) |\
| sun\_alt        | float        |            | Sun Altitude |
| sun\_dir        | str          |            | Sun direction (arrow) |
| sun\_next\_rise  | str          | Nov 2024   | Next sunrise time |
| sun\_next\_rise\_h | float       | Nov 2024   | Next sunrise in hours |
| sun\_next\_set   | str          | Nov 2024   | Next sunset time |
| sun\_next\_set\_h | float        | Nov 2024   | next sunset in hours |
| sun\_next\_astro\_twilight\_rise   | str    | Nov 2024   | Next astro twilight (sunrise) time |
| sun\_next\_astro\_twilight\_rise\_h | float  | Nov 2024   | Next astro twilight (sunrise) in hours |
| sun\_next\_astro\_twilight\_set    | str    | Nov 2024   | Next astro twilight (sunset) time |
| sun\_next\_astro\_twilight\_set\_h  | float  | Nov 2024   | next astro twilight (sunset) in hours |
| moon\_alt       | float        |            | Moon Altitude |
| moon\_dir       | str          |            | Moon direction (arrow) |
| moon\_phase\_str | str          |            | Moon phase string (Waxing/Waning) |
| moon\_glyph     | str          |            | Moon glyph HTML character |
| moon\_phase     | float        |            | Moon phase (percentage) |
| moon\_cycle\_percent | float    |            | Current moon cycle percentage |
| moon\_next\_rise | str          | Nov 2024   | Next moon-rise time |
| moon\_next\_rise\_h | float      | Nov 2024   | Next moon-rise in hours |
| moon\_next\_set  | str          | Nov 2024   | next moon-set time |
| moon\_next\_set\_h | float       | Nov 2024   | Next moon-set in hours |
| smoke\_rating   | str          |            | Smoke rating |
| smoke\_rating\_status | str     |            | Smoke rating data status (will indicate if data is old) |
| kpindex        | float        |            | K-P Index |
| kpindex\_rating | str          |            | K-P Index text rating (LOW/HIGH) |
| kpindex\_trend  | str          |            | K-P Index trend (arrow) |
| kpindex\_status | str          |            | \[LEGACY] K-P Index data status (will indicate if data is old) |
| ovation\_max    | int          |            | Aurora Ovation score for current location |
| ovation\_max\_status | str      |            | \[LEGACY] Aurora Ovation data status (will indicate if data is old) |
| aurora\_data\_status | str      | Mar 2025   | Aurora data status (will indicate if data is old) |
| aurora\_mag\_bt         | float | Mar 2025   | Interplanetary Magnetic Field strength \[nT] - 20m average |
| aurora\_mag\_gsm\_bz     | float | Mar 2025   | Interplanetary Magnetic Field direction (+North/-South) - 20m average |
| aurora\_plasma\_density | float | Mar 2025   | Solar Wind density \[1/cm³] - 20m average |
| aurora\_plasma\_speed   | float | Mar 2025   | Solar Wind speed \[km/s] - 20m average |
| aurora\_plasma\_temp    | int   | Mar 2025   | Solar Wind temperature \[Kelvin] - 20m average |
| aurora\_n\_hemi\_gw      | int   | Mar 2025   | Hemispheric power - Northern Hemisphere (Gigawatts) |
| aurora\_s\_hemi\_gw      | int   | Mar 2025   | Hemispheric power - Southern Hemisphere (Gigawatts) |
| owner          | str          |            | Owner |
| location       | str          |            | Location name |
| lens\_name      | str          |            | Lens description |
| alt            | float        |            | Lens Altitude |
| az             | float        |            | Lens Azimuth |
| camera\_name    | str          |            | Camera INDI name |
| camera\_friendly\_name | str    |            | Camera friendly name (configured in DB) |

## Image Variables

These values are populated from image data.  Will only be populated if the capture process is running within the last 15 minute.

| Name           | Type         | Add Date   | Info |
| -------------- | ------------ | ---------- | ---- |
| exposure       | float        | Nov 2025   | Exposure in seconds |
| exp\_elapsed    | float        | Nov 2025   | The amount of time it required to receive exposure since it was requested |
| gain           | float        | Nov 2025   | Gain |
| binmode        | int          | Nov 2025   | Bin mode |
| temp           | float        | Nov 2025   | Image sensor temperature |
| adu            | float        | Nov 2025   | Image adu |
| sqm            | float        | Nov 2025   | Janky SQM |
| stars          | int          | Nov 2025   | Star count |
| detections     | int          | Nov 2025   | Line/Meteor count |
| process\_elapsed | float       | Nov 2025   | Image processing time |
| dew\_heater\_status | str       | Nov 2025   | Dew Heater Status |
| fan\_status     | str          | Nov 2025   | Fan Status |
| wind\_dir       | str          | Nov 2025   | Wind direction |
| sensor\_temp\_0<br>sensor\_temp\_1<br>...<br>sensor\_temp\_59 | float | Nov 2025 | System temperatures as reported by psutil |
| camera\_sqm\_raw\_mag | float    | Feb 2026   | Camera SQM Raw Magnitude |
| sensor\_user\_0  | float        | Nov 2025   | Camera Temperature |
| sensor\_user\_1  | float        | Nov 2025   | Dew Heater Duty Cycle |
| sensor\_user\_2  | float        | Nov 2025   | Dew Point |
| sensor\_user\_3  | float        | Nov 2025   | Frost Point |
| sensor\_user\_4  | float        | Nov 2025   | Fan Duty Cycle |
| sensor\_user\_5  | float        | Nov 2025   | Heat Index |
| sensor\_user\_6  | float        | Nov 2025   | Wind direction (degrees) |
| sensor\_user\_7  | float        | Nov 2025   | Device SQM Magnitude |
| sensor\_user\_8  | float        | Feb 2026   | Camera SQM Magnitude |
| sensor\_user\_9  | float        | Feb 2026   | Camera SQM ADU |
| sensor\_user\_10<br>sensor\_user\_11<br>...<br>sensor\_user\_59 | float | May 2024 | Temperature, Humidity, etc data |

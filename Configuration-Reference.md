# Legacy Page

This page has not been updated in a while and is no longer maintained.  There are many more settings in the config, but the config is fully managed via the web interface.

# General

All configuration is read from the database.  Almost all of the configuration is managed via the web interface.
You may use the config.py utility to manipulate the configuration from the command line.

| Setting             | Default     | Description |
| ------------------- | ----------- | ----------- |
| CAMERA\_INTERFACE    | indi        | (str) Default camera interface |
| INDI\_SERVER         | localhost   | (str) Hostname for INDI server |
| INDI\_PORT           | 7624        | (int) Port for INDI server |
| INDI\_CAMERA\_NAME    |             | (str) Camera name (if multiple cameras connected) |
| CCD\_CONFIG          |             | (dict) Indi configuration parameters for CCD |
| > NIGHT > GAIN      |             | (int) Gain/ISO for night time |
| > NIGHT > BINNING   |             | (int) Bin mode for night time |
| > MOONMODE > GAIN    |            | (int) Gain/ISO for moon mode|
| > MOONMODE > BINNING |            | (int) Bin mode for moon mode|
| > DAY > GAIN        |             | (int) Gain/ISO for day time |
| > DAY > BINNING     |             | (int) Bin mode for day time |
| INDI\_CONFIG\_DEFAULTS |            | (dict) Indi default configuration parameters |
| > PROPERTIES        |             | (dict) Indi properties (number) |
| > TEXT              |             | (dict) Indi properties (text) |
| > SWITCHES          |             | (dict) Indi switches |
| CCD\_EXPOSURE\_MAX    | 15.0        | (float) Maximum exposure time |
| CCD\_EXPOSURE\_MIN    | Auto detected | (float) Minimum exposure time |
| CCD\_EXPOSURE\_DEF    | CCD\_EXPOSURE\_MIN | (float) Default/starting exposure |
| EXPOSURE\_PERIOD     | 15.0        | (float) Seconds between beginning of each exposure (Night) |
| EXPOSURE\_PERIOD\_DAY | 15.0        | (float) Seconds between beginning of each exposure (Day) |
| FOCUS\_MODE          | false       | (bool) Focus mode is used to take exposures as quickly as possible to aid in focusing |
| FOCUS\_DELAY         | 4.0         | (float) Delay between exposures during focus mode |
| CFA\_PATTERN         |             | (str) Override CFA pattern |
| SCNR\_ALGORITHM      |             | (str) SCNR (green reduction) algorithm |
| WBR\_FACTOR          | 1.0         | (float) Red Balance Adjustment Factor |
| WBG\_FACTOR          | 1.0         | (float) Green Balance Adjustment Factor |
| WBB\_FACTOR          | 1.0         | (float) Blue Balance Adjustment Factor |
| AUTO\_WB             | false       | (bool) Automatic white balance adjustment |
| CCD\_COOLING         | false       | (bool) Enable CCD cooling |
| CCD\_TEMP            | 15.0        | (float) Target CCD temperature |
| TEMP\_DISPLAY        | c           | (str) Temperature display conversion c = celcius, f = fahrenheit, k = kelvin |
| CCD\_TEMP\_SCRIPT     |             | (str) External script used for CCD temperature.  Used when a camera does not support temperature measurements. |
| GPS\_TIMESYNC        | false       | (bool) Sync system time from GPS |
| TARGET\_ADU          | varies      | (int) Target image brightness to calculate exposure time |
| TARGET\_ADU\_DEV      | 10          | (int) Deviation +/- from target ADU to recalculate exposure time (night) |
| TARGET\_ADU\_DEV\_DAY  | 20          | (int) Deviation +/- from target ADU to recalculate exposure time (day) |
| ADU\_ROI             | \[]          | (array) Region of interest to calculate ADU (x1, y1, x2, y2) - Note: ROI calculated using bin 1 coordinates, scaled for bin value |
| DETECT\_STARS        | true        | (bool) Enable star detection |
| DETECT\_STARS\_THOLD  | 0.6         | (float) Star detection threshold |
| DETECT\_STARS\_METHOD | template    | (str) Star detection method: template or sep |
| DETECT\_STARS\_SEP\_THOLD | 5.0      | (float) SEP detection threshold, in sigma above the local background noise |
| DETECT\_STARS\_SEP\_MAX\_RADIUS | 20  | (int) SEP maximum source semi-major axis in pixels, rejects blooming and artifacts |
| DETECT\_METEORS      | false       | (bool) Enable meteor detection |
| DETECT\_MASK         |             | (str) Image file to use for detection mask |
| DETECT\_DRAW         | false       | (bool) Draw detected objects on original image |
| SQM\_ROI             | \[]          | (array) Region of interest for SQM and Star detection |
| LOCATION\_LATITUDE   |             | (float) Your latitude for astrometric calculations |
| LOCATION\_LONGITUDE  |             | (float) Your longitude for astrometric calculations |
| TIMELAPSE\_ENABLE    | true        | (bool) Enable timelapse, keogram, and star trail creation |
| DAYTIME\_CAPTURE     | true        | (bool) Perform day time image capture |
| DAYTIME\_TIMELAPSE   | true        | (bool) Generate timelapse from day time images |
| DAYTIME\_CONTRAST\_ENHANCE | false  | (bool) Perform CLAHE contrast enhancement on day time images |
| NIGHT\_CONTRAST\_ENHANCE   | false  | (bool) Perform CLAHE contrast enhancement on night time images |
| NIGHT\_SUN\_ALT\_DEG   | -6          | (degrees) Altitude of Sun to calculate beginning and end of night |
| NIGHT\_MOONMODE\_ALT\_DEG   | 0      | (degrees) Altitude of Moon to enable night time "moon mode" |
| NIGHT\_MOONMODE\_PHASE     | 33     | (percent) Minimum illumination of Moon to enable night time "moon mode" |
| WEB\_EXTRA\_TEXT      |             | (str) File to include in web info box |
| KEOGRAM\_ANGLE       | 0           | (float) Angle of image rotation for keogram generation |
| KEOGRAM\_H\_SCALE     | 100         | (int) Horizontal scaling of keograms |
| KEOGRAM\_V\_SCALE     | 33          | (int) Vertical scaling of keograms |
| KEOGRAM\_LABEL       | true        | (bool) Label keogram timeline |
| STARTRAILS\_MAX\_ADU  | 50          | (int) Max ADU/brightness of image to be included in star trails |
| STARTRAILS\_MASK\_THOLD    | 190    | (int) Minimum threshold for star mask generation for star trails |
| STARTRAILS\_PIXEL\_THOLD   | 1.0    | (float) Cutoff percentage of pixels in mask to eliminate images from star trails |
| STARTRAILS\_TIMELAPSE     | True   | (bool) Generate star trails timelapse video |
| STARTRAILS\_TIMELAPSE\_MINFRAMES | 250  | (int) Minimum number of frames for star trails timelapse |
| IMAGE\_FILE\_TYPE     | jpg         | (string) Image output type, jpg or png |
| IMAGE\_FILE\_COMPRESSION   |        | (dict) Default compression values for image types |
| IMAGE\_FOLDER        |             | (string) Base folder to save images |
| IMAGE\_LABEL         | true        | (bool) Add image timestamps labels |
| IMAGE\_LABEL\_TEMPLATE     |        | (str) Template for image label |
| IMAGE\_EXTRA\_TEXT    |             | (string) Filename containing extra text for image |
| IMAGE\_DEBAYER       | Auto detected | (string) OpenCV debayering algorithm |
| NIGHT\_GRAYSCALE     | false       | Convert image to grayscale at night|
| DAYTIME\_GRAYSCALE   | false       | Convert image to grayscale during day |
| IMAGE\_ROTATE        |             | (str) Image rotation (cv2 enum) |
| IMAGE\_FLIP\_V        | true        | (bool) Flip images vertically |
| IMAGE\_FLIP\_H        | true        | (bool) Flip images horizontally |
| IMAGE\_SCALE         | 100         | (percent) Image scaling factor |
| IMAGE\_CROP\_ROI      | \[]          | (array) Region of interest to crop image (x1, y1, x2, y2) |
| IMAGE\_SAVE\_FITS     | false       | (bool) Save raw FITS image data |
| IMAGE\_EXPORT\_RAW    | ""          | (string) Export raw images this file format |
| IMAGE\_EXPORT\_FOLDER |             | (string) Folder to export raw tiff files |
| IMAGE\_STACK\_METHOD  | average     | (string) Method to use for image stacking |
| IMAGE\_STACK\_COUNT   | 1           | (int) Number of images to stack (1 = disabled) |
| IMAGE\_STACK\_ALIGN   | false       | (bool) Register/align images |
| IMAGE\_ALIGN\_DETECTSIGMA | 5       | (int) Alignment sensitivity |
| IMAGE\_ALIGN\_POINTS  | 50          | (int) Alignment sensitivity |
| IMAGE\_ALIGN\_SOURCEMINAREA | 10    | (int) Alignment point minimum area |
| IMAGE\_STACK\_SPLIT   | false       | (bool) Split screen stack |
| IMAGE\_EXPIRE\_DAYS   | 30          | (days) Number of days to keep original images before deleting |
| TIMELAPSE\_EXPIRE\_DAYS    | 365    | (days) Number of days to keep timelapse, keogram, and star trails before deleting |
| FFMPEG\_FRAMERATE    | 25          | (fps) Target frames per second for timelapse videos |
| FFMPEG\_BITRATE      | 2500k       | (kilobytes) Target data rate for timelapse video compression |
| FFMPEG\_VFSCALE      | ""          | (str) Scaling option for ffmpeg |
| FFMPEG\_CODEC        | libx264     | (str) Codec for encoding timelapse videos |
| TEXT\_PROPERTIES     |             | (dict) Default text properties (font, size, etc) |
| > FONT\_FACE         |             | (str) OpenCV font name |
| > FONT\_HEIGHT       | 30          | (pixels) Font height |
| > FONT\_X            | 15          | (pixels) Font X offset |
| > FONT\_Y            | 30          | (pixels) Font Y offset |
| > FONT\_COLOR        | \[200, 200, 200] | (array) R, G, B font color values |
| > FONT\_AA           | LINE\_AA     | (str) OpenCV antialiasing algorighm |
| > FONT\_SCALE        | 0.8         | (float) Font scaling factor |
| > FONT\_THICKNESS    | 1           | (int) Font weight |
| > FONT\_OUTLINE      | true        | (bool) Enable black outline of text |
| > DATE\_FORMAT       | %Y%m%d %H:%M:%S | (str) Date string format |
| ORB\_PROPERTIES      |             | (dict) Sun and moon org drawing properties |
| > MODE              | ha          | (str) Orb Mode - ha = Hour Angle, az = Azimuth, alt = Altitude , off = Off|
| > RADIUS            | 9           | (pixels) Radius of orbs |
| > SUN\_COLOR         | \[255, 255, 255] | (array) R, G, B Color of sun orb |
| > MOON\_COLOR        | \[128, 128, 128] | (array) R, G, B Color of moon orb |
| FILETRANSFER        |             | (dict) File tranfer configuration |
| > CLASSNAME         |             | (str) File transfer class |
| > HOST              |             | (str) Hostname for file transfer |
| > PORT              | 0           | (int) Port for file transfer (null for protocol default) |
| > USERNAME          |             | (str) Username for file tranfer |
| > PASSWORD          |             | (str) Password for file tranfer |
| > PRIVATE\_KEY       |             | (str) Path to a private key file (ssh) |
| > PUBLIC\_KEY        |             | (str) Path to a public key file (ssh) |
| > TIMEOUT           | 5.0         | (float) Timeout for file transfer before failing |
| > CERT\_BYPASS       | true        | (bool) Bypass certificate validation for file transfers |
| > REMOTE\_IMAGE\_NAME | latest.{0}  | (str) Python template for remote file name of latest image, extension is automatically selected from IMAGE\_FILE\_TYPE |
| > LIBCURL\_OPTIONS   | {}          | (dict) Additional libcurl options for pycurl based methods |
| > REMOTE\_IMAGE\_FOLDER        |      | (str) Remote folder to upload latest image |
| > REMOTE\_METADATA\_NAME       | latest\_metadata.json | (str) Filename for remote metadata upload |
| > REMOTE\_METADATA\_FOLDER     |      | (str) Remote folder to upload metadata |
| > REMOTE\_VIDEO\_FOLDER        |      | (str) Remote folder to upload time lapse videos |
| > REMOTE\_KEOGRAM\_FOLDER      |      | (str) Remote folder to upload keograms |
| > REMOTE\_STARTRAIL\_FOLDER    |      | (str) Remote folder to upload star trails |
| > REMOTE\_ENDOFNIGHT\_FOLDER   |      | (str) Remote folder to upload Allsky EndOfNight data |
| > UPLOAD\_IMAGE        | 0           | (int) Upload latest image every X frames |
| > UPLOAD\_METADATA     | false       | (bool) Enable upload of image metadata |
| > UPLOAD\_VIDEO        | false       | (bool) Enable timelapse video uploads |
| > UPLOAD\_KEOGRAM      | false       | (bool) Enable keogram uploads |
| > UPLOAD\_STARTRAIL    | false       | (bool) Enable star trail upload |
| > UPLOAD\_ENDOFNIGHT   | false       | (bool) Enable EndOfNight data upload.  This is the data.json file for https://github.com/thomasjacquin/allsky-website |
| MQTTPUBLISH           |             | (dict) MQTT configuration |
| > ENABLE              | false       | (bool) Enable MQTT publishing |
| > TRANSPORT           | tcp         | (str) MQTT Transport - tcp or websockets |
| > HOST                |             | (str) MQTT/Mosquitto server |
| > PORT                | 8883        | (int) MQTT port, 1883 = standard, 8883 = TLS |
| > USERNAME            |             | (str) MQTT user |
| > PASSWORD            |             | (str) MQTT password |
| > BASE\_TOPIC          | indi-allsky | (str) Base topic for MQ messages |
| > QOS                 | 0           | (int) MQTT QoS for messages |
| > TLS                 | true        | (bool) Use TLS for MQTT connection |
| > CERT\_BYPASS         | true        | (bool) Bypass certificate validation for MQTT connection |
| FITSHEADERS           |             | (array) FITS headers
| LIBCAMERA             |             | (dict) libcamera configuration |
| > IMAGE\_FILE\_TYPE     | dng         | (str) Image type for libcamera |
| > EXTRA\_OPTIONS       |             | (str) Extra options for libcamera-still |

Flolevac
1. Open map view
1. Select "Zoned cleanup" mode
1. Draw a zone covering whole map
1. Take a screenshot of a whole map
1. Hold a "Start" button to copy zones coordinates to a clipboard
1. Save copied coordinates (e.g. in notes app)
1. Check approximated coordinates of three corners of the zone drawn in previous step:
    1. Select "Go" mode
    1. Mark a point near the chosen corner
    1. Hold a "Start" button to copy points coordinates to a clipboard
    1. Saved copied coordinates
1. Using coordinates of the zone retrieved in step 5 and three points from step 5 you can calculate exact coordinates of three corners of a zone

Xiaomi Home
1. Open map view in Xiaomi Home
1. Open dev tools in Home Assistant
1. Call service `vacuum.send_command` with different parameters to estimate your vacuums coordinates system. Point `[25500, 25500]` is usually very close to the docking station, difference of 1000 translates to 1 meter distance. If your vacuum is unable to get to a desired point try changing coordinates in the opposite way.
1. Estimate coordinates of a zone that will cover a whole map
1. Call service `xiaomi_miio.vacuum_clean_zone` with estimated coordinates
1. Take a screenshot of a map with a marked zone

Gimp
1. Open the screenshot taken in step 4 in an image editor (e.g. GIMP or Paint)
1. Check coordinates of each corner of a zone
1. Use retrieved pairs of coordinates to calibrate the map

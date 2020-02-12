FloleVac
1. Open a map view
1. Select a "Zoned cleanup" mode
1. Draw a zone covering whole map
   ![flole_1](https://raw.githubusercontent.com/wiki/PiotrMachowski/lovelace-xiaomi-vacuum-map-card/images/flole_1.jpg)
1. Take a screenshot of a whole map
1. Hold a "Cleanup" button to copy zones coordinates to a clipboard.
   Example result: `[[21628,25321,36028,31971,1]]`
1. Save copied coordinates (e.g. in a notes app)
1. Check approximated coordinates of three corners of the zone drawn in previous step:
   1. Select a "Go" mode
   1. Mark a point near the chosen corner
      1. ![flole_2](https://raw.githubusercontent.com/wiki/PiotrMachowski/lovelace-xiaomi-vacuum-map-card/images/flole_2.jpg)
      1. ![flole_3](https://raw.githubusercontent.com/wiki/PiotrMachowski/lovelace-xiaomi-vacuum-map-card/images/flole_3.jpg)
      1. ![flole_4](https://raw.githubusercontent.com/wiki/PiotrMachowski/lovelace-xiaomi-vacuum-map-card/images/flole_4.jpg)
   1. Hold a "Start" button to copy points coordinates to a clipboard
      1. Example result a: `[21800,31800]`
      1. Example result b: `[21800,25250]`
      1. Example result c: `[35800,25450]`
   1. Save copied coordinates
1. Using coordinates of the zone retrieved in step 5 and three points from step 7 you can calculate exact coordinates of three corners of a zone:
   ![flole_5](https://raw.githubusercontent.com/wiki/PiotrMachowski/lovelace-xiaomi-vacuum-map-card/images/flole_5.jpg)
   1. Coordinates of a zone consist of 5 numbers: `[[x_1, y_1, x_2, y_2, repeats]]`. Number of repeats will not be used not used for calibration.
   1. Coordinates of each point consist of 2 numbers: `[x, y]`
   1. Coordinates of a corner near the point "a" (`[21800,31800]`) will be the closest values for corresponding axis from zones coordinates: `[21628, 31971]`
   1. Coordinates of a corner near the point "b" (`[21800,25250]`) will be the closest values for corresponding axis from zones coordinates: `[21628, 25321]`
   1. Coordinates of a corner near the point "c" (`[35800,25450]`) will be the closest values for corresponding axis from zones coordinates: `[36028, 25321]`

Gimp
1. Open the screenshot of a map taken at point 4 in an image editor (e.g. GIMP or Paint)
1. Crop it according to your requirements
   ![flole_6](https://raw.githubusercontent.com/wiki/PiotrMachowski/lovelace-xiaomi-vacuum-map-card/images/flole_6.jpg)
1. Check coordinates of corners chosen in step 7 of FloleVac section
   ![flole_7](https://raw.githubusercontent.com/wiki/PiotrMachowski/lovelace-xiaomi-vacuum-map-card/images/flole_7.png)
1. Use retrieved pairs of coordinates to calibrate the map

Final card calibration:
```yaml
calibration_points:
  - vacuum:
      x: 21628
      y: 31971
    map:
      x: 47
      y: 98
  - vacuum:
      x: 21628
      y: 25321
    map:
      x: 47
      y: 665
  - vacuum:
      x: 36028
      y: 25321
    map:
      x: 1278
      y: 665
```
Xiaomi Home
1. Open map view in Xiaomi Home
1. Open dev tools in Home Assistant
1. Call service `vacuum.send_command` with different parameters to estimate your vacuums coordinates system. Point `[25500, 25500]` is usually very close to the docking station, difference of 1000 translates to 1 meter distance. If your vacuum is unable to get to a desired point try changing coordinates in the opposite way.
1. Estimate coordinates of a zone that will cover a whole map
1. Call service `xiaomi_miio.vacuum_clean_zone` with estimated coordinates
1. Take a screenshot of a map with a marked zone

[Here](https://hackernoon.com/how-i-set-up-room-cleaning-automation-with-google-home-home-assistant-and-xiaomi-vacuum-cleaner-9149e0267e6d) is a pretty good explanation how to find out coordinates for different points on the map. There is just one mistake: `[25500, 25500]` is not always exactly at the position of a docking station.
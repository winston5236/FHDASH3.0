芳和實驗中學 環境監測系統 (Fanghe Experimental High School – Environmental Monitoring Dashboard)

A single-page web dashboard that shows live air-quality and climate readings from sensors on campus. The home page is a rotatable 3D model of the school, where every room is its own box and each sensor is marked in place. Selecting a station opens its detailed dashboard and 24-hour trend charts.

Files
File	Purpose
school_dashboard_3d.html	The whole app (HTML + CSS + JS in one file)
FHLOGO.png	School logo shown in the header (must sit next to the HTML file)

schoolgrounds_base.png (the old 2D map image) is no longer used.

Running it
Put school_dashboard_3d.html and FHLOGO.png in the same folder.
Open the HTML file in a browser, or serve the folder locally (recommended if your browser blocks requests from file://):
python3 -m http.server 8000

then visit http://localhost:8000/school_dashboard_3d.html.

An internet connection is required. The page loads these libraries from the jsDelivr CDN: Chart.js, Three.js r128, and Three.js OrbitControls. Sensor data comes from the LASS network.
Features

Home (3D map)

Drag to rotate, scroll or pinch to zoom, right-click or two-finger drag to pan.
Hover a room to see its name, building and floor.
Mode selector (top right): PM2.5, temperature, humidity, CO2, TVOC. Each sensor dot and its label take the color of the current level.
Each sensor also has a soft pulsing glow in 3D, in the same color as its dot.
Click a sensor dot to open that station's dashboard.

Station dashboard (unchanged from the previous version)

PM2.5 gauge with status, temperature, relative humidity, CO2, TVOC. The rain-chance card is currently a fixed 0% placeholder.
Trend buttons open a 24-hour chart, averaged into 15-minute bins, with a color legend for the thresholds.
Sensors and data

Data is fetched every 60 seconds from pm25.lass-net.org (latest reading per device; history for the charts).

Key	Station	Device ID	3D location
A	小芳堂	B827EB63D1C8	穿堂 (1F, 一棟) (to be confirmed)
B	司令台	B827EBC2994D	Outdoor point at the track edge (to be confirmed)
C	學務處	B827EB797224	學務/外展中心 (二棟)
D	健康中心	B827EB900BF5	健康中心 (二棟)

If a station shows -- or the status stays on 同步中, the sensor itself may need a refresh. The page does not report individual fetch failures.

How the 3D map is built

The model is generated from the campus guide map. All the data lives in the 3D CAMPUS MAP section at the bottom of the script.

Buildings: 一棟 國中部 (bottom band, by the gate), 二棟 高中部 (middle band), 三棟 高中部 (northeast block).
Floors: each building has four rows in the guide map, and each row is one floor.
Rooms: each room is written as name x0 x1, using the pixel coordinates of the guide map. A building's rows are listed top to bottom exactly as drawn.
Ground areas: sports fields, courts, gardens, plaza and car park are flat colored areas in GROUNDS.
Common edits
To change	Edit
Which row is 1F	TOP_IS_1F (false = bottom row is 1F)
Floor height / building depth	FH, DEP
Rename or move a room	its entry in BUILDINGS
Move a sensor	SENSORS: use { k: 'A', room: '房間名' } for a room, or { k: 'B', pos: [x, y, z] } for a free point
Add or change a ground area	GROUNDS

Room names used for sensors must match a name in BUILDINGS exactly.

Known limitations
Room positions and floor order were taken from the guide map and are not yet verified in person. Please report any room that is in the wrong place.
Not yet modeled: the far-right toilet strips, stair columns and the 通廊.
Sensor values still come from the four existing LASS devices. Rooms without a sensor show no data.
The glow is a visual indicator only. It does not simulate airflow.
Planned ideas (not implemented)
Airflow-style gradient glow between rooms (inferred spread based on room connections and timing, not measured flow).
Floor selector or exploded view.
Click a room to open its dashboard once rooms have their own sensors.
Per-sensor data adapters for different sensor sources.
24-hour replay on the 3D map.
Offline state for rooms or stations with no data.

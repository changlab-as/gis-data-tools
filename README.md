# gis-data-tools

A collection of Python utilities for processing GPS and GIS data, with workflows
for comparing GPX track and waypoint data, converting GPS track and waypoint
files into a KML file, and extracting polygon coordinates from Google My Maps
exports (KML) into CSV.

## Utilities

### 1. GPX Trackpoint and Waypoint Distance Check

`match_trkpt_wpt.py` compares waypoints against trackpoints to identify
waypoints that are located too far from the recorded track (> 5 meters).
This helps identify waypoints that may be inaccurately positioned. Update option
is provided when waypoint(s) are offroute.

### 2. GPX to KML Conversion

`gpx2mymapkml.py` combines trackpoints and waypoints GPX files into a KML
file for visualization on Google My Maps. This allows GPS tracks and waypoint
locations to be viewed together on Google My Maps. The script also uses the
lab's plant controlled vocabulary spreadsheet to translate field survey
numbering codes into human-readable plant IDs. This links GPS locations
with standardized plant identifiers, making field observations easier to
navigate and visualize.

### 3. Google My Maps KML to CSV Conversion

`mymapkml2csv.py` extracts polygon geometry data from a KML file exported from
Google My Maps, and converts the data into CSV format for integration into the
lab's datasheet. The resulting CSV includes survey site names, GPS coordinates,
and plant species recorded at each site.

## Requirements

- Python 3.11
- Poetry

## Installation

Clone the repository:

```
git clone <repository-url>
cd gis-data-tools
```

Install dependencies using Poetry:

```
poetry install
```

Activate the virtual environment:

```
poetry env activate
```

or

```
$ eval $(poetry env activate)
```

You can also run commands directly through Poetry without activating
the environment:

```
poetry run python <script-path>
```

## Usage

Run each utility from the project root directory.

### Validate GPX trackpoints and waypoints

```
poetry run python src/gis_data_tools/match_trkpt_wpt.py
```

### Convert GPX files to KML

```
poetry run python src/gis_data_tools/gpx2mymapkml.py
```

### Extract polygon data from KML to CSV

```
poetry run python src/gis_data_tools/mymapkml2csv.py
```

## Running Tests

### Run the test suite using pytest:

```
poetry run pytest
```

To run a specific test module:

```
poetry run pytest tests/test_gpx_match.py
poetry run pytest tests/test_mymapkml2csv.py
```



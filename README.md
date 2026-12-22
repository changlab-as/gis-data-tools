# gis-data-tools

A collection of Python utilities for processing GPS and GIS data, with workflows
for validating GPX files, converting GPS tracks and waypoints into KML, and
extracting polygon coordinates from Google My Maps exports (KML) into CSV.

## Utilities

### 1. GPX Trackpoint and Waypoint Validation

    `match_trkpt_wpt.py` compares trackpoints and waypoints from GPX files to
    check whether waypoints are located sufficiently close (< 5 meters) to the
    recorded GPS track. This helps identify waypoints that may be inaccurately
    positioned or located too far from the actual route. Update option is provided
    when waypoint(s) are offroute.

### 2. GPX to KML Conversion

    `gpx2mymapkml.py` combines trackpoints and waypoints GPX files into a KML
    file for visualization on Google My Maps. This allows GPS tracks and waypoint
    locations to be viewed together on Google My Maps.

### 3. Google My Maps KML to CSV Conversion

    `mymapkml2csv.py` extracts polygon geometry data from a KML file from
    Google My Maps, and converts the data into CSV format to include on the lab's
    datasheet.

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



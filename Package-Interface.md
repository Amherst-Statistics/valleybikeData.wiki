# Functions

## Import

* `get_raw` - read raw data (.csv, same functionality as in original ValleyBikes package)
* `get_point_data` / `get_trip_data` - (some sort of filter) read clean data, options can include `from`, `to`, `user`, `route` etc.
* `get_stops` - return number of stops, location of stops (if `detailed = TRUE`), and plot of stops (if `plot = TRUE`)
* `get_stats` - given some `route_id`, return some stats (wrapper for `get_distance`, `get_duration` etc.)

# Datasets

## ValleyBike

* `trips` - add trip distance
* `users`
* `stations` - add number of trips starting and ending at every station
* sample point data (?)
* remote raw .csv files
* remote clean by-month files

## Supporting (?)

* PVTA Stops
* Weather
* Income and demographics shapefiles

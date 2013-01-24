# Set up a Development Environment

## Initial steps
The initial steps for setting up a development environments must follow the instructions found in OpenTripPlanner wiki (see [install](https://github.com/openplans/OpenTripPlanner/wiki/Install) section).

Take in account when following this instructions, the repository that has to be cloned differs. Our respository's URI is: https://github.com/solidrockit/OpenMove.git. Remember to use this instead of OpenTripPlanner's git repository.

## Build the transit and street graph
Before starting the server the graph with transit data must be generated. We have some configuration files with sample data. The paths in this files must be changed before running the opentripplaner-build-graph module:
* Line 30: Path to OpenStreetMap cache
* Line 49: Path to OpenTripPlanner graph to be generated.

There are several configuration files stored in opentripplanner-graph-builder/graph_config:
* grapth_vitoriagasteiz.xml: Configuration files to generate graph with Vitoria-Gasteiz transit data.
* local_gtfs.xml: Configuration files to generate a graph based on custom GTFS file. This file is stored locally and its path must be changed in line 14. Several ZIP files with GTFS data are available in Owncloud.






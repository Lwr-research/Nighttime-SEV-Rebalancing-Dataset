This data package consists of two parts: the raw source data and the processed benchmark instances.

Raw Data (mobike_shanghai_sample_updated.csv):
This file contains the original real-world bike-sharing trip records from Shanghai. The dataset includes ten columns: orderid (trip order ID), bikeid (bike identifier), userid (user identifier), start_time and end_time (trip timestamps), start_location_x/y and end_location_x/y (WGS84 coordinates of the trip origin and destination), and track (a sequence of GPS coordinate points representing the actual travel path, separated by the "#" symbol).

Processed Instances (Small_Instances, Middle_Instances, and Large_Instances):
Based on the spatial-temporal demand patterns extracted from the raw Mobike data, we generated the benchmark instances for our optimization model. These instances are categorized into three folders by problem scale. Each instance is provided as a plain text (.txt) file containing five columns:

Column 1: Node ID.
Column 2 & 3: X and Y coordinates of the node (derived and calibrated from the raw spatial data).
Column 4: Vehicle battery level (normalized to a range between 0 and 1).
Column 5: Station indicator.
Note: In every .txt file, the first and last rows both represent the central depot (dispatch center).

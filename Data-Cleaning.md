**Data Processing from GPS raw data and terMITes data**

From Raw terMITes data that are produced every 0.5sec
This script keeps one value every 10 sec

`````
python filterRawterMITes.py
`````
This will produce a file (LOG00045_every10sec.csv) (specify the name of the file in the python script) with one value every 10 sec.

The following script merges the GPS data (assuming that GPS data are produced every 10 sec) and the terMItes one using this script 

`````
python concatenateRawGPS_and_terMItes.py
`````

This will produce the final file with GPS and TerMITes data aligned in 
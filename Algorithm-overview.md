# Automated registration: current steps

## Scan data (Scan class)

Loading scan data into a Scan class using pandas.read_csv and doing all the pre-processing implemented so far:

<img src="https://github.com/mattbv/TLTR/blob/master/doc/scan_class_flowchart.svg" width="480" alt="Scan class">


## Coarse registration

Running the coarse registration on a pair of Scan objects (classes). These Scans were already loaded and pre-processed according to the steps shown above.

<img src="https://github.com/mattbv/TLTR/blob/master/doc/coarse_registration_flowchart.svg" width="480" alt="Coarse registration">
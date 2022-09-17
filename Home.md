Welcome to the solarvic wiki!

# Purpose

Calculate possible cost savings for a PV installation on schools.
Power generation using PV panels on schools can generate large savings as the power consumption at the school is highest during the daytime when power generation is also maximal. 

## Inputs:

* Power consumption of school
* Longitude and latitude of the school
* Size and configuration of the PV panels (azimuth, tilt, size)

## Output:

* Estimated cost savings per year

## Logic:

1. Calculate estimated kWh output in AC equivalent for a range of azimuths and tilts
    1. Query Wac from NREL for given latitude and longitude
    1. Calculate hourly Wac average based on estimates provided by NREL
1. Calculate estimated power output of PV installation
    1. Read in configuration of PV installation
    2. Compute daily power output for PV installation based on hourly averages
    1. Estimate monthly production based on daily estimate
1. Estimate typical consumption for school and non-school days
1. Calculate difference between supply and demand 


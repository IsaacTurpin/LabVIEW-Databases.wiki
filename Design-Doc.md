# Overview
This project will acquire data over serial connection from an Arduino. The data acquired will be values read from various Thermocouples. The name, device ID, and location of each Thermocouple will be inputted as controls on the front panel. The LabVIEW program will read this data and save it to a database of the user's choosing, along with the data from the controls to group data to a specific Thermocouple. As well as this, the LabVIEW program will save the average value of a run to a database upon completion. This will allow users to have easy, organised access to the raw measurements, mean measurements, device, and location of the device for each run of the program.

# Requirements
* Acquire data over serial connection
* Have controls for necessary run data
* The ability to save data to a relational database
* The ability to save data to a non-relational database

# Front Panel Design
Insert wireframe here?

# Code Structure
* Producer/consumer design pattern with 3 while loops - One to register and communicate user events from the front panel, one to read data, one to save data to a database
* Utilise channel wires to implement producer/consumer design pattern, transferring data between loops

# Database Design
This project will use SQLite as the relational database option, and MongoDB as the non-relational database option.

## SQLite
3 tables - Devices, Raw Measurements, Summary Measurements <br />
**Devices Table:** <br />
4 columns - DeviceID, Name, Type, Location <br />
**Raw Measurements Table:** <br />
5 columns - MeasurementID, DeviceID, Timestamp, Value, Unit <br />
**Summary Measurements Table:** <br />
8 columns - SummaryID, DeviceID, StartTime, EndTime, MeanValue, MinValue, MaxValue, Unit <br />

Use the SQLite Library package in LabVIEW to connect to and communicate with a SQLite database.

## MongoDB
3 collections - Devices, Raw Measurements, Summary Measurements
Use a JSON string to save JSON files to a collection in the database. To connect to MongoDB... Python 

# Tests
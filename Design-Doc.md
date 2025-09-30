# Overview
This project will acquire data over serial connection from an Arduino. The data acquired will be values read from various sensors like thermocouples. The name, device ID, and location of each sensor will be inputted as controls on the front panel. The LabVIEW program will read this data and save it to a database of the user's choosing, along with the data from the controls to group data to a specific sensor. As well as this, the LabVIEW program will save the average value of a run to a database upon completion. This will allow users to have easy, organised access to the raw measurements, mean measurements, device, and location of the device for each run of the program.

# Requirements
* Acquire data over serial connection
* Have controls for necessary run data
* The ability to save data to a relational database
* The ability to save data to a non-relational database

# Front Panel Design
<img width="850" height="626" alt="image" src="https://github.com/user-attachments/assets/56f0fbce-dba2-4886-b753-ec609121dc97" />

COM port selector <br />
Dialog box containing Thermocouple information <br />
SQLite Checkbox <br />
MongoDB Checkbox <br />
Confirm details button <br />
Start Button <br />
Stop Button <br />

Implement with a sequential design, each step should be disabled and greyed out until the step above is completed to ensure no manual errors are caused

# Code Structure
* Producer/consumer design pattern with 3 while loops - One to register and communicate user events from the front panel, one to read data, one to save data to a database
* Utilise channel wires to implement producer/consumer design pattern, transferring data between loops
* Event-driven - code will be controlled from user events (button presses), handled in the user events while loop

# Database Design
This project will use SQLite as the relational database option, and MongoDB as the non-relational database option.

## SQLite
Use DB Browser to create database, execute SQL queries, and have a visual platform to view the database on

Data sent from LabVIEW will be saved in to tables

3 tables - Devices, Raw Measurements, Summary Measurements

**Devices Table:** <br />
4 columns - DeviceID, Name, Type (e.g. thermocouple or other type of sensor), Location <br />
**Raw Measurements Table:** <br />
5 columns - MeasurementID, DeviceID, Timestamp, Value, Unit (e.g. degrees Celsius) <br />
**Summary Measurements Table:** <br />
8 columns - SummaryID, DeviceID, StartTime, EndTime, MeanValue, MinValue, MaxValue, Unit <br />

Use the SQLite Library package in LabVIEW to connect to and communicate with a SQLite database.

## MongoDB
Use MongoDB Compass to create database, collections, and view contents

Data sent from LabVIEW will be saved as a JSON file to a collection

3 collections - Devices, Raw Measurements, Summary Measurements
* Use Python to save to MongoDB as there is no driver to connect directly to LabVIEW
* Use Python nodes to call a Python script from LabVIEW
* Limited to Python 3.9 for LabVIEW compatibility
* Use pymongo library to connect to MongoDB as other methods require Python 3.10 or higher
* Limited to MongoDB 4.4.29 for pymongo compatibility 

# Tests
## Unit Tests
* Serial read test - Confirm LabVIEW is reading Arduino string successfully 
* SQLite insert test - insert a fake measurement and verify the row exists by using DB Browser
* MongoDB insert test - insert a fake measurement and verify JSON file exists in MongoDB Compass
* Summary data test - assert that the mean values are correct


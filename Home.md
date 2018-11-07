# Welcome to the Scan3D wiki!

## Biological dataset:
A biological dataset is a **set of images** (_eg_: RGB images), used to reconstruct the plant 3D structure, associated with a **set of metadata** of different nature: biological, hardware & software.

## Biological MetaData:
Biological metadata are informative of the biological object and its growth conditions.

Here is a list of biological metadata and their definition:
* **species**: the species of the biological object analysed, _eg_: "Arabidopsis thaliana";
* **seed stock**: an identifier of the seed stock used, _eg_: "Col-0", "186.AV.L1", ...;
* **plant id**: an identifier for the plant, _eg_: "GT1";
* **growth environment**: , _eg_: "Lyon - Indoor";
* **growth conditions**: growth condition used, _eg_: "LD", "SD", "LD+SD";
* **treatment**: specific treatment applied, if any, _eg_: "Auxin 1mM";
* **DAG**: Days After Germination or age of the plant in days, _eg_: 40;
* **sample**: part of the plant used, if any, _eg_: "main stem"; 
* **experiment id**: an identifier for the experiment, _eg_: "dry plant";
* **dataset id**: the Omero dataset identifier for the biological datase, _eg_: 12;

## Hardware Metadata and Scan Settings:

Here is a list of hardware metadata and their definition:
* **frame**: scanner frame type and version, _eg_: "30profile v1";
* **X_motor**: type of motor used for the X axis, _eg_: "X-Carve NEMA23";
* **Y_motor**: type of motor used for the Y axis, _eg_: "X-Carve NEMA23";
* **Z_motor**: type of motor used for the Z axis, _eg_: "X-Carve NEMA23";
* **pan_motor**: , type of motor used for the camera pan axis, _eg_: "Dynamixel";
* **tilt_motor**: , type of motor used for the camera tilt axis, _eg_: "Gimball";
* **sensor**: type of sensor used during acquisition, _eg_: "Sony alpha";
* **scan_os**: , _eg_: "";

The metadata dictionary made of `frame`, `X_motor`, `Y_motor`, `Z_motor`, `pan_motor` & `tilt_motor` define the **hardware_id** used in the `README.md`.

The `sensor` metadata could be more detailed, for example as a dictionary or a reference to a **sensor_id** database?

## Software Versioning and history:

# List of functional pipes tested

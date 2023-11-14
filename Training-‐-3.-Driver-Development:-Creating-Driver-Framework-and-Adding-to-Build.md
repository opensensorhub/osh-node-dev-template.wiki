## Requirements
* Java Programming Language: Entry Level Experience
* Lab 2 complete

## Create Sensor Module from sensorhub-driver-template

### Copy Driver Template
* Right-click and copy sensorhub-driver-template

![step1](https://github.com/opensensorhub/osh-node-dev-template/assets/135364586/215f8471-665c-4d70-94a0-c9bbafca8b05)

### Paste Template Back Into Sensors Directory
* Right-click the sensors folder and paste

![step2](https://github.com/opensensorhub/osh-node-dev-template/assets/135364586/d48e013c-a47f-40a4-8a6a-904c4dc6d7e9)

### Name Module
Assign a new name, in this case, sensorhub-driver-simulation

![step3](https://github.com/opensensorhub/osh-node-dev-template/assets/135364586/21450405-6616-4e3a-9442-601daccddd42)

### Successfully Created Module

![step4](https://github.com/opensensorhub/osh-node-dev-template/assets/135364586/8b8c8ea7-a032-49ab-b864-066037e9f9ad)

## Updating Package Name
### Refactor Package Name
1. Navigate to the driver package and right-click on the package
2. Select Rename

![step5](https://github.com/opensensorhub/osh-node-dev-template/assets/135364586/d7fe7a51-bcad-4731-b5b6-86c9ae4c813f)

### Change Package Name
1. Provide a new name; in this case, simulated
2. Select Refactor

![step6](https://github.com/opensensorhub/osh-node-dev-template/assets/135364586/483a083d-4e9d-47ae-8a5d-029c10b936e6)

### Refactored Package Name

![step7](https://github.com/opensensorhub/osh-node-dev-template/assets/135364586/edb77b5a-1048-4110-b61d-3ab309bb6b81)

## Updating Driver Build Scripts
### Editing Driver build.gradle
Open sensorhub-driver-simulation/build.gradle

![step8](https://github.com/opensensorhub/osh-node-dev-template/assets/135364586/56ff7657-743b-4eab-9210-067a4cf673a8)

### Update Driver Name
Edit description: This field contains the name that will be assigned to your driver and is visible in OpenSensorHub

“Simulated Sensor Driver”

![step9](https://github.com/opensensorhub/osh-node-dev-template/assets/135364586/7fc1c001-bd63-4fe3-9b2a-2886d3e7a759)

### Update Driver Description
Edit ext.details: This field contains the description assigned to your driver and is visible in OpenSensorHub

“Driver Simulation - OpenSensorHub Driver Development Labs”

![step10](https://github.com/opensensorhub/osh-node-dev-template/assets/135364586/159ab94b-54df-4110-b92a-5fbb025ce71d)

### Update Manifest Details
Edit the Details within the ext.pom block

id – nickaname, e-mail, etc<br/>
name – self-explanatory<br/>
organization – company name<br/>
organizationUrl – self-explanatory

![step11](https://github.com/opensensorhub/osh-node-dev-template/assets/135364586/8911d052-9a9d-4fb8-98a3-99f8191f7bd9)

## Adding sensor-driver-simulation to Build Target
Updating and Building


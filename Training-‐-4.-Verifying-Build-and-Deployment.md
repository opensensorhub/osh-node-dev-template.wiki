## Requirements
* Java Programming Language: Entry Level Experience
* JRE (or JDK) Installed on machine hosting OpenSensorHub
* Training 3 complete

## Verifying Build
### Navigate to Build Target

![step1](https://github.com/opensensorhub/osh-node-dev-template/assets/135364586/8b2fe565-0b96-43ee-8071-f292b776015c)

### Unzip Archive

![step2](https://github.com/opensensorhub/osh-node-dev-template/assets/135364586/1f16c00a-8ad5-414f-8372-cd2129c23cee)

### Navigate to Extracted Folder/Directory

![step3](https://github.com/opensensorhub/osh-node-dev-template/assets/135364586/b1d5f905-1f5a-452a-a6ab-628b989d6a8c)

### Launch Server – Run Corresponding Script

* Windows – launch.bat
* Linux – launch.sh

### On Successful Launch

![step4](https://github.com/opensensorhub/osh-node-dev-template/assets/135364586/cef7a51e-75e0-4469-a005-23043759af6f)

* Console log will display initialization messages
* Final initialization message reads:
INFO ModuleRegistry [ModuleRegistry-1] - Module 'SOS Service' [5cb05c9c-9e08-4fa1-8731-ff41e246bdc1] started

![step5](https://github.com/opensensorhub/osh-node-dev-template/assets/135364586/84f0a4f8-e354-42e1-8cda-0a24293462f6)

### Launch Front End in Web Browser
* [http://localhost:8181/sensorhub/admin](http://localhost:8181/sensorhub/admin)

![step6](https://github.com/opensensorhub/osh-node-dev-template/assets/135364586/7cca3697-0478-4a5d-a1a1-c6f72edae0a6)


### Log In

* Username: admin
* Password: admin

![step7](https://github.com/opensensorhub/osh-node-dev-template/assets/135364586/0b36dfff-3f9d-4dc9-bad8-7471e47546cd)

### Adding Sensor Module

1. Right-click in blank area within "Sensors" drawer
2. Select "Add New Module"

![step8](https://github.com/opensensorhub/osh-node-dev-template/assets/135364586/2cdd433e-7c1d-4930-9fe6-cbcd2990f134)

### Verify Driver Module Is Listed
Simulated Sensor Driver listed with version, description information, and author

![step9](https://github.com/opensensorhub/osh-node-dev-template/assets/135364586/6af9d172-f7d0-4b3d-a17b-b4073fac45e5)

### Closing Remarks
* At this point you have
1. Created a skeleton for the Simulated Driver
2. Configured the build scripts to build and include the driver module in the build target
3. Deployed the instance of OpenSensorHub
4. Verified the Simulated Driver module is recognized by OpenSensorHub

* Next Steps
1. Begin adding functionality to driver
2. Build, redeploy, and test
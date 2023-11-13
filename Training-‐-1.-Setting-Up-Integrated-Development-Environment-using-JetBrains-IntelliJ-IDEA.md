## Requirements

### Java SDK
* v1.4: requires Java 8
* v2.0: requires Java 11
* [https://www.openlogic.com/openjdk-downloads](https://www.openlogic.com/openjdk-downloads)

### GIT
* [https://git-scm.com/download/win](https://git-scm.com/download/win)

### Optional
* Have completed [Training ‐ Setting Up Development Environment](https://github.com/opensensorhub/osh-node-dev-template/wiki/Training-%E2%80%90-Setting-Up-Development-Environment)

### JetBrains IntelliJ IDEA
* [IntelliJ IDEA](https://www.jetbrains.com/idea/)

## Launch IDE
![step1](https://github.com/opensensorhub/osh-node-dev-template/assets/135364586/ff2d2ef2-945e-44e2-87e6-fe13e5c70528)

### Opening Existing Project
* Prerequisite: [Training ‐ Setting Up Development Environment](https://github.com/opensensorhub/osh-node-dev-template/wiki/Training-%E2%80%90-Setting-Up-Development-Environment).
* If incomplete, skip to step 8

1. Select Open

![step2](https://github.com/opensensorhub/osh-node-dev-template/assets/135364586/8561da86-85d6-4fce-b032-8f91b73bee02)

2. Navigate to OSH SDK Location and click OK

![step3](https://github.com/opensensorhub/osh-node-dev-template/assets/135364586/08a84a00-4bc0-4e5b-8acd-bd073999ba4e)

### Downloading OSH SDK from GitHub
1. Clone OSH SDK directly from GIT

![step4](https://github.com/opensensorhub/osh-node-dev-template/assets/135364586/9ea27c2d-06ab-443c-801e-d6a462430eba)

2. Enter URL for Git Repository (1) and press Clone (2)

![step5](https://github.com/opensensorhub/osh-node-dev-template/assets/135364586/e985ca79-c56b-412f-89db-73c7a1d8a825)

3. Wait for cloning to complete (i.e. download)

![step6](https://github.com/opensensorhub/osh-node-dev-template/assets/135364586/a92b02c3-ae22-4e3a-9fc9-eb1cc1233372)

4. Trust project (if prompted)

![step7](https://github.com/opensensorhub/osh-node-dev-template/assets/135364586/904ca8b8-9aa0-4ad5-b338-e781eb87559b)

5. Success!

![step8](https://github.com/opensensorhub/osh-node-dev-template/assets/135364586/61ceffac-2f7e-492a-9902-5dba787eea11)

### Branch Checkouts
v1.4 – JDK 8
* Checkout master branch (osh-node-dev-template SDK)
* Checkout osh-core master branch
* Checkout osh-addons master branch
* Checkout osh-core/lib-ogc master branch

v2.0 – JDK 11
* Checkout v2-upgrade branch (osh-node-dev-template SDK)
* Checkout osh-core v2 branch
* Checkout osh-addons v2 branch
* Checkout osh-core/lib-ogc master branch

1. Git Branch Selection
2. osh-node-dev-template available branches
3. osh-core and osh-addons submodules
Each one lists the currently selected branch and provides a selection list to checkout a specific branch.

* Make sure you are consistent in the checkouts as per above!

![step9](https://github.com/opensensorhub/osh-node-dev-template/assets/135364586/cf1b8a49-41e7-440d-8e51-fa806c68dcaf)

### Update Settings
1. Open Settings

![step10](https://github.com/opensensorhub/osh-node-dev-template/assets/135364586/7ca201bf-6c65-430a-818d-982ec2301458)

2. Settings Dialog: Setting Java Complier
Set the appropriate Java version

![step11](https://github.com/opensensorhub/osh-node-dev-template/assets/135364586/ba7933a9-a955-4661-8bba-8fb80026f476)

3. Settings Dialog: Setting Gradle JVM
Set the appropriate Java version

![step12](https://github.com/opensensorhub/osh-node-dev-template/assets/135364586/7f2038e1-0aa8-48a3-a573-80ce251cbc22)

### Project JAVA SDK
1. Open Project Structure

![step13](https://github.com/opensensorhub/osh-node-dev-template/assets/135364586/797d120b-95e5-41c0-ad94-1d9f707e3a36)

2. Set the appropriate Java Project SDK

![step14](https://github.com/opensensorhub/osh-node-dev-template/assets/135364586/b1629d9e-ba04-4aac-bd0c-ad5199fa877f)

### Building in IDE with Gradle
1. Open Gradle tool

![step15](https://github.com/opensensorhub/osh-node-dev-template/assets/135364586/ed0f04af-880b-4513-8a8a-4376280c9d81)

2. Modify Build Configuration (Right Mouse Click)

![step16](https://github.com/opensensorhub/osh-node-dev-template/assets/135364586/405de450-a37f-45db-944a-a0629012836b)

3. Exclude Execution of Unit Tests

![step17](https://github.com/opensensorhub/osh-node-dev-template/assets/135364586/5b656327-5bfe-48a3-a98f-32271724b374)

### Select and Run Build Configuration

![step18](https://github.com/opensensorhub/osh-node-dev-template/assets/135364586/5318c2fc-f965-4c18-9edd-abf602dc49a6)

### Verifying Build
* A successful build will generate the build subdirectory
* The build will contain subdir distributions
* The zip file is the build target
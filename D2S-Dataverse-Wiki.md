This repository contains an instance of Dataverse Project for that works as research data repository. It was cloned and configured from the [Dataverse-Docker](https://github.com/IQSS/dataverse-docker) repository from IQSS.

The project life-cycle was planned and managed in the scope of Design-to-Software course in TUWien, with Tomazs Miksa as product owner.

In this wiki we will cover the working procedures and steps for each Sprint during the project life-cycle.

## Sprint #1 - Environment Setup and Tuning 
In this first sprint we worked on setting up the environment and add some configurations following the stories were added to it.
### Environment Setup
* Linux based operating system (Ubuntu)
* Check if Java 8.0 is installed to the environment, if not use this command:
`sudo apt install openjdk-8-jdk`
* Start by cloning dataverse-docker (from IQSS) to `~/TUWien` directory using this command: `https://github.com/IQSS/dataverse-docker.git`
* Then, execute the `initial.bash` file from the new cloned repository.
* Clone this (D2S-Dataverse) repository using this command `https://github.com/samihabakri/D2S-Dataverse.git` and rename the cloned folder to be `dataverse`. 
> stick to the directory preferences if you want to benefit from `.bash` file that I will add to facilitate build and deployment, and to get the best of below instructions
* Install Docker using this command: `sudo apt install docker.io`
* Install Docker-Compose (follow the steps in [this article](https://linuxize.com/post/how-to-install-and-use-docker-compose-on-ubuntu-18-04/) to do so
* Go to the cloned directory (`~/TUWien/Dataverse-docker`) and perform the next commands to build and start the dataverse instance:
  * sudo docker-compose build
  * sudo docker-compose up

Now you can go to [localhost:8085](http://localhost:8085) and start your instance of dataverse.

### Development Environment
Want to configure this installed and running instance? follow the next steps to install the preferred IDE and to deploy new instances according to your configuration:
* Install intellij Ultimate on your environment (you can use your students' email to get a license for one year)
* Clone this repository to `~/TUWien/Dataverse-docker/` directory, which will generate new folder named `D2S-Dataverse`
* Import new project to intellij by importing `D2S-Dataverse` directory
* Import maven dependencies from the pom.xml file then generate sources
* Edit and code whatever you need, then execute install command in the Maven command line
* Copy the *.war file to `~/TUWien/dataverse-docker/dataversedock/dv/deps/`
* Perform build and up commands again to re-deploy dataverse with the new war file

This page shows in details what work has been done for each story within each sprint during the project life cycle.

## Sprint 01
### [#1](https://github.com/samihabakri/D2S-Dataverse/issues/1) As a researcher I want to upload my data to the repository so that people can download it
[Hasan Alkhatib](https://github.com/samihabakri/D2S-Dataverse/issues/1) - This story required the installation of dataverse instance. We used docker instance from IQSS/dataverse-docker repository. After following instructions in their repository, there will be a few steps remaining to complete the instance installation:
- Access docker container bash command.
- Change the `site.Url` in glassfish by executing these two commands:
  - `./asadmin create-jvm-options '-Ddataverse.siteUrl=http\://localhost\:8085'`
  - `./asadmin delete-jvm-options password'-Ddataverse.siteUrl=http\://demo.dataverse.org'`


### [#14](https://github.com/samihabakri/D2S-Dataverse/issues/14) As a repository operator, I want to customize the design of the repository, so that it looks similar to other our services. 

[Moumen Alisawe](https://github.com/samihabakri/D2S-Dataverse/issues/14)
  in this story, I added a CSS file in that name is /src/main/webapp/resources/css/IUG_Style.css  it contains the customization for the site 
    then declare  it in the praper position.  
### #2

##  Sprint #2 - create several tools.
in this sprint, we are going to develop maDMPs tools and dealing with[Dataverse](https://dataverse.org/)  API to create Dataverse within [Dataverse](https://dataverse.org/).

These tools ganna build using **PHP** scripting language.

To identify these tools please  look over these stories:
1. [maDMPs validator](https://github.com/samihabakri/D2S-Dataverse/issues/16).
2. [Website for maDMPs](https://github.com/samihabakri/D2S-Dataverse/issues/17).
3. [Dealing with Dataverse API ](https://github.com/samihabakri/D2S-Dataverse/issues/18).


For more Details we are going to write everything in this Section:
## Details.
 
### 1. [maDMPs validator](https://github.com/samihabakri/D2S-Dataverse/issues/16).
### 2. [Website for maDMPs](https://github.com/samihabakri/D2S-Dataverse/issues/17).


### 3. [Dealing with Dataverse API ](https://github.com/samihabakri/D2S-Dataverse/issues/18).
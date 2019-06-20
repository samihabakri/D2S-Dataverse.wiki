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

### [#16](https://github.com/samihabakri/D2S-Dataverse/issues/16) As a repository operator I want to validate maDMPs against a schema to ensure their compliance

[Ahmad Alhirthani](https://github.com/samihabakri/D2S-Dataverse/issues/16) - In this task I validated maDMP against the RDA DMP Common Standard schema. In order to achieve this task I used the following tools:
- [AJV](https://ajv.js.org/) script as a validating tool
- PHP scripting language to implement back-end coding

PS. Before starting, you must be sure from the version of AJV you are using. In this project we use [this version](https://cdnjs.cloudflare.com/ajax/libs/ajv/6.5.3/ajv.min.js). 

I tested it by performing these steps:
- I created a JSON schema file based on [RDA DMP common standard](https://github.com/RDA-DMP-Common/RDA-DMP-Common-Standard/blob/master/docs/index.md)
- I used a converted maDMP from a real DMP
- I used full maDMP from testing
- I used a web page to validate the maDMP to the schema we have
- I used Browserify which enable me to use require() function from NodeJS, since require() is not available in JavaScript

### [#17](https://github.com/samihabakri/D2S-Dataverse/issues/17) Website for maDMPs
in this task we created a website that prompt the user to insert a JSON object URL and then the website displays the 
json object content in appropriate style and this task done by php scripting language .  
Ps. all you need before starting this task is to have the json object URL copy . 


### [#18](https://github.com/samihabakri/D2S-Dataverse/issues/18)
for the front-end everything is okay but, for the back-end there is some problem in the Datavers API 
there is a description on this issue    [#18](https://github.com/samihabakri/D2S-Dataverse/issues/18) 
while I try to develop the back-end I faced a lot of problems in the api request in the first I tried to develop it using php but because of the problem I wrote some issues someone suggests to use pyDataverse it's a python library that design to deal with Dataverse api.   

### [#22](https://github.com/samihabakri/D2S-Dataverse/issues/22)Add schema.org to the website that displays maDMPs.
- A web page was created to load madmp, madmp is read through the php language, and its contents are displayed in a coordinated format.
- The schema.org code has been added to the webpage that was taken from [schema.org](https://schema.org).
- A web page was then checked through [Google tool](https://search.google.com/structured-data/testing-tool/u/0/?hl=en).
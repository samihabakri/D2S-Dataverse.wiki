In this task we we want to validate maDMP against the RDA DMP Common Standard schema. maDMP is almost a JSON file. Our work is to compare between to JSON files ( maDMP file and RDA DMP Common Standard schema file). AJV https://ajv.js.org/ is a tool that can be used for this purpose. We use PHP to implement this task. Before start you must be sure from the version of AJV you are using. In this project we use this version: https://cdnjs.cloudflare.com/ajax/libs/ajv/6.5.3/ajv.min.js. The first step is creating a JSON schema file based on RDA DMP common standard https://github.com/RDA-DMP-Common/RDA-DMP-Common-Standard/blob/master/docs/index.md. 
 
https://json-schema.org




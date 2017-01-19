# Unofficial ANM File Format description

###### Date: 2017.01 | Version: 0.1

**Glossary**
    
    GR - Ghost Recon,
    GRE - Ghost Recon engine
    RSB - Red Storm Bitmap

## Table of contents

**1.**  [Introduction](https://github.com/AlexKimov/010Editor-Templates-GR/wiki/ANM-File-Format#introduction])

**2.**  [Overview](https://github.com/AlexKimov/010Editor-Templates-GR/wiki/ANM-File-Format#overview)

**3.**  [Sections](https://github.com/AlexKimov/010Editor-Templates-GR/wiki/ANM-File-Format#sections)
    
## Introduction
This document describes the structure of the ANM file format used by the **GRE**. The **GR** game **ANM** files are stored in "Motion" folder of the original game and have an extension of ".anm". 

## Overview
The **ANM** is animation data file used to store 3d object animation data. You can create the **ANM** files with an official developer plugin for 3DS Max. 

### Overall file structure
The **ANM** file format have one main section and two signatures as shown in the **ANM** file structure. 

#### Table 1. ANM file structure
| №     | Section                   | Description                        | 
| :---- | :------------------------ | :--------------------------------- |   
| **1** | File Header               | File properties                     |
| **2** | Animation keys Section    | Animation data                     | 
| **3** | ENDANM signature          | File end                  |

## Sections

### File Header Section

The _file header_ is 21 bytes long.

##### Table 2. File header structure
| Length | Type     | Description                                  | Value       |
| :----- | :--      | :------------------------------------------- | :---------- |
| 4      | integer  | File signature length. Equal to 9.           | 9           |
| 9      | string   | File signature: always equal to 'BeginANM.'. | "BeginANM." |
| 4      | datetime | File creation date.                          | variable    |
| 4      | datetime | File modified date.                          | variable    |

### Animation keys Section

##### Table 3. Animation keys Section structure
| Length | Description                                  | 
| :----- | :------------------------------------------- |
| 4      | Section Header                               |
| 4      | Animation Properties                         | 
| 4      | Position keys array                          | 
| 4      | Rotation keys array                          | 

##### Table 5. Section Header
| Length | Type    | Description                                        | Value           |
| :----- | :----   | :------------------------------------------------- | :-------------- |
| 4      | integer | Section size.                                      | variable        |
| 4      | integer | Unknown variable                                   |         | 
| 4      | integer | "Version." string length. Equal to 8.              | 8               |
| 8      | string  | "Version." string.                                 | "Version."      | 
| 4      | integer | Version value.                                     |         | 
| 4      | integer | Name string length.         |         | 
| 13     | string  | Name" string.                            | | 
 
##### Table 4. Animation Properties
| Length | Type     | Description                                  | Value       |
| :----- | :--      | :------------------------------------------- | :---------- |
| 4 | integer | Position OutOfRange Type | 0 - const, 1 - cycle, 3 - ping-pong |
| 4 | integer | Rotation OutOfRange Type | 0 - const, 3 - ping-pong |
| 4 | integer | Unknown variable | |
| 4 | float | | Unknown variable |
| 2 | integer | Unknown variable | |
| 4 | integer | Unknown variable  | |
| 2 | integer | Unknown variable | |
| 4 | integer | Unknown variable | |  
| 1 | byte  | Unknown variable | |
| 1 | byte  | Unknown variable | | 
| 1 | byte  | Unknown variable | |  

##### Table 5. Position keys
| Length | Type     | Description                                  | Value       |
| :----- | :--      | :------------------------------------------- | :---------- | 
| 4 | integer | Keys Count | |
| **Keys Array** |
| 4 | integer | Controller Type | 3 - Linear Position, 5 - TCB Position |
| **if (ControllerType = 3) 5 vars** |
| 4 | integer | Unknown variable | |
| 4 | float | Time | |
| 4 | float | X | |
| 4 | float | Y | |
| 4 | float | Z | |
| **if (ControllerType = 5) 8 vars** |
| 4 | integer | Unknown variable | |
| 4 | float | Time | |
| 4 | float | X | |
| 4 | float | Y | |
| 4 | float | Z | |
| 4 | float | Tension | |
| 4 | float | Contunioty | |
| 4 | float | Bias | |     
    
##### Table 6. Rotation keys
| Length | Type     | Description                                  | Value       |
| :----- | :--      | :------------------------------------------- | :---------- |
| 4 | integer | Keys Count | |
| **Keys Array** |
| 4 | integer | Unknown variable | |
| 4 | integer | Controller Type | 4 - Linear Rotation |
| 4 | float | Time | |
| 4 | float | Unknown variable | |
| 4 | float | Unknown variable | |
| 4 | float | Unknown variable | |
| 4 | float | X | |
| 4 | float | Y | |
| 4 | float | Z | |
| 4 | float | Angle | |   

### ENDANM signature

EndANM signature is 11 bytes long.

##### Table 7. EndANM
| Length | Description                                    |
| :----: | :--------------------------------------------: | 
| 4      | EndPOB signature length. Equal to 7.           | 
| 7      | EndPOB signature: always equal to 'EndANM.'.   | 


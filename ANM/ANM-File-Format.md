# Unofficial ANM File Format description

###### Date: 2017.01 | Version: 0.8

**Glossary**
    
    GR - Ghost Recon,
    GRE - Ghost Recon engine
    RSB - Red Storm Bitmap

**-TODO-**
    
    1. Determine unknown variables.

## Table of contents

**1.**  [Introduction](https://github.com/AlexKimov/010Editor-Templates-GR/wiki/ANM-File-Format#introduction])

**2.**  [Overview](https://github.com/AlexKimov/010Editor-Templates-GR/wiki/ANM-File-Format#overview)

**3.**  [Sections](https://github.com/AlexKimov/010Editor-Templates-GR/wiki/ANM-File-Format#sections)
  
[Appendix A.](https://github.com/AlexKimov/010Editor-Templates-GR/wiki/ANM-File-Format#appendix-a)
  
## Introduction
This document describes the structure of the ANM file format used by the **GRE**. The **GR** game **ANM** files are stored in "Motion" folder of the original game and have an extension of ".anm". 

## Overview
The **ANM** is animation data file used to store 3d object animation data (destruction 
animations actually). You can create the **ANM** files with an official developer plugin for 3DS Max 3..5. 

### Overall file structure
The **ANM** file format have two sections and one ending signature as shown in the **ANM** file structure . 

#### Table 1. ANM file structure
| №     | Section                   | Description                        | Links |  
| :---- | :------------------------ | :--------------------------------- | :--- |  
| **1** | File Header               | File properties                     | see [Table 2](https://github.com/AlexKimov/010Editor-Templates-GR/wiki/ANM-File-Format#table-2-file-header-structure) |
| **2** | Animations section    | Animation data                     | see [Table 3](https://github.com/AlexKimov/010Editor-Templates-GR/wiki/ANM-File-Format#table-3-animations-section) |
| **3** | ENDANM signature          | File end                  | see [Table 11](https://github.com/AlexKimov/010Editor-Templates-GR/wiki/ANM-File-Format#table-11-endanm) |

## Sections

### File Header Section

The *file header* contains the basic properties of the **ANM** file. It is 21 bytes long. 

##### Table 2. File header structure
| Length | Type     | Description                                  | Value       |
| :----- | :--      | :------------------------------------------- | :---------- |
| 4      | integer  | File signature string length. Equal to 9.           | 9           |
| 9      | string   | File signature string: always equal to 'BeginANM.'. | "BeginANM." |
| 4      | datetime | File creation date.                          | variable    |
| 4      | datetime | File modified date.                          | variable    |

> Do not try to read the file if the signature does not match *BeginANM* value.

### Animations section

The second section of the file contains animation data. The basic structure of the _Animations keys section_ is shown in the [Table 3](https://github.com/AlexKimov/010Editor-Templates-GR/wiki/ANM-File-Format#table-3-animation-keys-section-structure).

##### Table 3. Animations section structure
| № | Description                                  | Links |
| :-- | :--------------------------------- | :---- |
| 1 | Nodes count | The number of nodes contain animation data (4 bytes integer) |  |  
| 2 | Animations array | It is an array of animation data, repeated for the number of Nodes count | see [Table 4](https://github.com/AlexKimov/010Editor-Templates-GR/wiki/ANM-File-Format#table-4-animations-data-structure) |

##### Table 4. Animations array structure
| № | Description                                  | Links |
| :----- | :--------------------------------- | :---- |
| **1**      | Section Header                      | see [Table 5](https://github.com/AlexKimov/010Editor-Templates-GR/wiki/ANM-File-Format#table-5-section-header) |
| **2**     | Animation Properties                 | see [Table 6](https://github.com/AlexKimov/010Editor-Templates-GR/wiki/ANM-File-Format#table-6-animation-properties) |
| **3**     | Position keys                  | see [Table 7](https://github.com/AlexKimov/010Editor-Templates-GR/wiki/ANM-File-Format#table-7-position-keys-structure) |
| **4**     | Rotation keys                 | see [Table 9](https://github.com/AlexKimov/010Editor-Templates-GR/wiki/ANM-File-Format#table-9-rotation-keys-structure) |

#### Section Header

The _Section Header_ contains the section properties: size in bytes, identification number, version and vehicle node name. Identification number and version are constant numbers.

##### Table 5. Section Header
| **№** | Length | Type    | Description                                        | Value           |
| :-- | :----- | :----   | :------------------------------------------------- | :-------------- |
| **1** | 4      | integer | Section size.                                      |        |
| **2** | 4      | integer | Section ID.                                  |  50      | 
| **3** | 4      | integer | "Version." string length.             | 8               |
| **4** | 8      | string  | "Version." string.                                 | "Version."      | 
| **5** | 4      | integer | Version value.                                     |    1     | 
| **6** | 4      | integer | Vehicle node name string length.         |         | 
| **7** |        | string  | It is a string contains a vehicle node name.                            | | 
 
#### Animation Properties subsection

The Animation Properties subsection contains basic animation properties. 

##### Table 6. Animation Properties
| **№** | Length | Type     | 3ds max type |  Description         | Value       |
| :-- | :----- | :------- | :------------- | :----------------------------- | :---------- |
| **1** | 4 | integer |  | Position OutOfRange Type | 0 - const, 1 - cycle, 3 - ping-pong | 
| **2**| 4 | integer |  | Rotation OutOfRange Type | 0 - const, 1 - cycle, 3 - ping-pong |
| **3**| 4 | integer |  |  Unknown constant. | 0 |
| **4**| 2 | integer |  |  Unknown constant. | 0 |
| **5**| 2 | integer |  |  Unknown constant. | 65535 |
| **6**| 2 | integer |  |  Unknown constant. | 32639 |
| **7**| 2 | integer |  |  Unknown constant. | 128 |
| **8**| 4 | float |  | Unknown constant.  | 4800 |
| **3**| 4 | integer |  |  Unknown constant. | 0 |
| **9**| 1 | byte  |  |  Unknown constant. | 0 |
| **10**| 1 | byte  |  |  Unknown constant. | 0  | 
| **11**| 1 | byte  |  |  Unknown variable. |  | 
   
#### Position keys subsection

The Position keys subsection contains information about keys for the object's position animation. 

##### Table 7. Position keys structure
| **№** | Length | Type | 3ds max type | Description                                  | Value       |
| :-- |:----- | :-- | :------------ | :------------------------------------------- | :---------- | 
| **1** | 4 | integer | integer | The number of Position Keys | |
| **2** |  | array | | The following is the Position keys array, repeated for the number of _Position Keys_ |

##### Table 8. Position keys array
| **№** | Length | Type | 3ds max type | Description                                  | Value       |
| :-- |:----- | :-- | :------------ | :------------------------------------------- | :---------- | 
|  | 4 | integer | | Controller Type | 3 - Linear Position, 5 - TCB Position |
| **if ControllerType = 3 then next there are a 5 variables** |
| **1** | 4 | integer | | Unknown constant. | 0 |
| **2** | 4 | float | frames | Time | |
| _Position coordinates (x,y,z)_ | - | - | - |   |
| **3** | 4 | float | float | X | |
| **4** | 4 | float | float | Y | |
| **5** | 4 | float | float | Z | |
| **if (ControllerType = 5) then next there are a 8 variables** |
| **1** | 4 | integer | | Unknown constant. | 0 |
| **2** | 4 | float | frames | Time | |
| _Position coordinates (x,y,z)_ | - | - | - |   |
| **3** | 4 | float | float | X | |
| **4** | 4 | float | float | Y | |
| **5** | 4 | float | Float | Z | |
| **6** | 4 | float | | Tension | |
| **7** | 4 | float | | Contunioty | |
| **8** | 4 | float | | Bias | |  

#### Rotation keys subsection

The Rotation keys subsection contains information about keys for the object's rotation animation. 

##### Table 9. Rotation keys subsection
| **№** | Length | Type | 3ds max type | Description                                  | Value       |
| :-- |:----- | :-- | :------------ | :------------------------------------------- | :---------- | 
| **1** | 4 | integer | integer | The number of Rotation Keys | |
| **2** |  | array | | The following is the Rotation keys array, repeated for the number of _Rotation Keys_ |

##### Table 10. Rotation keys array
| **№** | Length | Type | 3ds max type | Description        | Value       |
| :-- | :----- | :--  | :-- | :------------------------------------------- | :---------- |
| **1** | 4 | integer | | Unknown variable | 0 |
| **2** | 4 | integer | integer | Controller Type | 4 - Linear Rotation |
| **3** | 4 | float | frames | Time | |
| **4** | 4 | float | | Unknown variable | |
| **5** | 4 | float | | Unknown variable | |
| **6** | 4 | float | | Unknown variable | |
| _Quaternion rotation values (x, y, z, w)_ |
| **1** | 4 | float | float | X | |
| **2** | 4 | float | float | Y | |
| **3** | 4 | float | float | Z | |
| **4** | 4 | float | float | Angle | |   

### ENDANM signature

*EndANM* signature is 11 bytes long. The structure is shown below.

##### Table 11. EndANM
| Length | Description                                    |
| :----: | :--------------------------------------------: | 
| 4      | EndPOB signature length. Equal to 7.           | 
| 7      | EndPOB signature: always equal to 'EndANM.'.   | 

## Appendix A. Maxscript examples

`<controller>.position.keys.count` - to get the number of Position keys 

`<controller>.rotation.keys.count` - to get the number of Rotation keys     

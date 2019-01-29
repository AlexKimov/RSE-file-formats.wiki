# Unofficial ANM File Format description

###### Date: 2019.01 | Version: 1.0

**Glossary**
    
    GR - Ghost Recon,
    GRE - Ghost Recon engine
    string - data type, null-terminated string
    float - data type, real number
    integer - data type, decimal number
    byte - data type, decimal number

## Table of contents

**1.**  [Introduction](https://github.com/AlexKimov/010Editor-Templates-GR/wiki/ANM-File-Format#introduction])

**2.**  [Overview](https://github.com/AlexKimov/010Editor-Templates-GR/wiki/ANM-File-Format#overview)

**3.**  [Sections](https://github.com/AlexKimov/010Editor-Templates-GR/wiki/ANM-File-Format#sections)
  
[Appendix A](https://github.com/AlexKimov/010Editor-Templates-GR/wiki/ANM-File-Format#appendix-a)
  
## Introduction
This document describes the structure of the ANM file format used by the **GRE**. The **GR** game **ANM** files are stored in "Motion" folder of the original game and have an extension of ".anm". 

## Overview
The **ANM** is animation data file used to store 3d object animation data (destruction 
animations actually). You can create the **ANM** files with an official developer plugin for 3DS Max 3..5. 

### Overall file structure

#### Table 1. ANM file structure
| №     | Section                   | Description                        | Links |  
| :---- | :------------------------ | :--------------------------------- | :--- |  
| **1** | File Header               |  | see [Table 2](https://github.com/AlexKimov/010Editor-Templates-GR/wiki/ANM-File-Format#table-2-file-header-structure) |
| **2** | Animations section    | Main data                     | see [Table 3](https://github.com/AlexKimov/010Editor-Templates-GR/wiki/ANM-File-Format#table-3-animations-section) |
| **3** | EndANM token          | "EndANM" string | see [Table 11](https://github.com/AlexKimov/010Editor-Templates-GR/wiki/ANM-File-Format#table-11-endanm) |

## Sections

### File Header Section

##### Table 2. File header structure
| Length | Type     | Description                                  | Value       |
| :----- | :--      | :------------------------------------------- | :---------- |
| 4      | integer  | string length  | 9           |
| 9      | string   |  | "BeginANM" |
| 4      | float | Version                          |     |
| 4      |  | File modified date in time_t format   | |

### Animations section

The second section of the file contains animation data. 

##### Table 3. Animations section structure
| № | Length | Type|  Description     | Links |
| :-- | :-- | :-- | :--------------------------------- | :---- |
| 1 | 4 |  integer | Number of the objects |  |  
| 2 |  |   | Objects and their animations | see [Table 4](https://github.com/AlexKimov/010Editor-Templates-GR/wiki/ANM-File-Format#table-4-animations-data-structure) |

##### Table 4. Animations data structure
| № | Description                                  | Links |
| :----- | :--------------------------------- | :---- |
| **1**      | Section Header                      | see [Table 5](https://github.com/AlexKimov/010Editor-Templates-GR/wiki/ANM-File-Format#table-5-section-header) |
| **2**     | Animation properties                 | see [Table 6](https://github.com/AlexKimov/010Editor-Templates-GR/wiki/ANM-File-Format#table-6-animation-properties) |
| **3**     | Position keys                  | see [Table 7](https://github.com/AlexKimov/010Editor-Templates-GR/wiki/ANM-File-Format#table-7-position-keys-structure) |
| **4**     | Rotation keys                 | see [Table 9](https://github.com/AlexKimov/010Editor-Templates-GR/wiki/ANM-File-Format#table-9-rotation-keys-structure) |

#### Section Header

##### Table 5. Section Header
| **№** | Length | Type    | Description                                        | Value           |
| :-- | :----- | :----   | :------------------------------------------------- | :-------------- |
| **1** | 4      | integer | Section size                                      |        |
| **2** | 4      | integer | Section ID                                        |  50      | 
| **3** | 4      | integer | String length                          | 8               |
| **4** | 8      | string  | "Version" string                                 | "Version"      | 
| **5** | 4      | integer | Version value                                     |         | 
| **6** | 4      | integer | string length                         |         | 
| **7** |        | string  | Name of the object string      | | 
 
#### Animation properties

##### Table 6. Animation Properties
| **№** | Length | Type     | 3ds max type |  Description         | Value       |
| :-- | :----- | :------- | :------------- | :----------------------------- | :---------- |
| **1** | 4 | integer |  | Position OutOfRange Type | 0 - const, 1 - cycle, 3 - ping-pong | 
| **2**| 4 | integer |  | Rotation OutOfRange Type | 0 - const, 1 - cycle, 3 - ping-pong |
| **3**| 4 | integer |  |  Unknown constant | 0 |
| **4**| 2 | integer |  |  Unknown constant | 0 |
| **5**| 2 | integer |  |  Unknown constant | 65535 |
| **6**| 2 | integer |  |  Unknown constant | 32639 |
| **7**| 2 | integer |  |  Unknown constant | 128 |
| **8**| 4 | float |  | Unknown constant  | 4800 |
| **3**| 4 | integer |  |  Unknown constant | 0 |
| **9**| 1 | byte  |  |  Unknown constant | 0 |
| **10**| 1 | byte  |  |  Unknown constant | 0  | 
| **11**| 1 | byte  |  |  Unknown variable |  | 
   
#### Position

##### Table 7. Position data structure
| **№** | Length | Type | Description                                  |
| :-- |:----- | :------------ | :------------------------------------------- |
| **1** | 4 | integer | The number of position keys | 
| **2** |  |  | Position keys array |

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

#### Rotation

##### Table 9. Rotation data structure
| **№** | Length | Type | Description                                  | Value       |
| :-- | :-- | :------------ | :------------------------------------------- | :---------- | 
| **1** | 4 | integer  | The number of Rotation Keys | |
| **2** |  |  | Rotation keys array |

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
| **4** | 4 | float | float | W | |   

### EndANM token

##### Table 11. EndANM
| Length | Description                                    | Vaslue |
| :----: | :--------------------------------------------: | ----: | 
| 4      | String length           | 7 | 
| 7      | 'EndANM' string |  |  
# Unofficial POB File Format description

###### Date: 2017.01 | Version: 0.8

**Glossary**
    
    GR - Ghost Recon,MATRIX
    GRE - Ghost Recon engine
    RSB - Red Storm Bitmap

**-TODO-**
    
    Unknown variables and constants.

## Table of contents

**1.**  [Introduction](https://github.com/AlexKimov/010Editor-Templates-GR/wiki/POB-File-Format#introduction)

**2.**  [Overview](https://github.com/AlexKimov/010Editor-Templates-GR/wiki/POB-File-Format#overview)

**3.**  [Sections](https://github.com/AlexKimov/010Editor-Templates-GR/wiki/POB-File-Format#sections)

&nbsp;&nbsp;**3.1** [File Header](https://github.com/AlexKimov/010Editor-Templates-GR/wiki/POB-File-Format#file-header) 

&nbsp;&nbsp;**3.2** [MaterialList Section](https://github.com/AlexKimov/010Editor-Templates-GR/wiki/POB-File-Format#materiallist-section) 

&nbsp;&nbsp;**3.3** [GeometryList Section](https://github.com/AlexKimov/010Editor-Templates-GR/wiki/POB-File-Format#geometrylist-section)

&nbsp;&nbsp;**3.4** [ObjectList Section](https://github.com/AlexKimov/010Editor-Templates-GR/wiki/POB-File-Format#objectlist-section)

## Introduction
This document describes the structure of the POB file format used by the **GRE** (Ghost Recon engine). **GR** (Ghost Recon) game **POB** files are stored in the "Model" folder and has an extension of ".pob". 

## Overview
The **POB** file contains the information about static, dynamic (animated) and moving in-game 3D objects: vehicles, aviation, military equipment, effect particles. For example, tanks or helicopters, guns, boats and explosion effects are stored in this type of game files. It includes information about materials, textures, 3d geometry, object's animations and additional data for a game engine, such as object tagging. The **POB** file can store only one tagged in-game object, e.g. one tank T82 or one machinegun. You can create the **POB** files with official developer plugin for 3DS MAX 3-5 version. 

### Overall file structure

The **POB** file format is divided into four major sections and three signatures between theme as shown in the POB file structure. 

##### Table 1. POB file structure
| №     | Section                   | Description                        | Links |
| :---- | :------------------------ | :--------------------------------- | :-- |   
| **1** | File Header Section    | File header                        | see [Table 2]() |
| **2** | BeginModel Signature      | -                                  | see [Table ]() | 
| **3** | 1. MaterialList Section   | Materials and textures information | see [Table ]() |
| **4** | 2. GeometryList Section   | Geometry objects data              | see [Table ]() |
| **5** | EndModel Signature        |  -                                 | see [Table ]() |
| **6** | 3. ObjectList Section     | Objects (nodes) hierarchy          | see [Table ]() |
| **7** | EndPOB signature          | -                                  | see [Table ]() |

##### Notes
> The file header has a fixed length; the other three sections are variable in length.

## Sections

### 0. File Header Section

#### Section overview

The fist file section contains the basic file properties. The POB header is 21 bytes long.

##### Table 2. File header structure
| Length | Type     | Description                                  | Value       |
| :----- | :--      | :------------------------------------------- | :---------- |
| 4      | integer  | File signature length. Equal to 9.           | 9           |
| 9      | string   | File signature: always equal to 'BeginPOB.'. | "BeginPOB." |
| 4      | datetime | File creation date.                          | variable    |
| 4      | datetime | File modified date.                          | variable    |

##### Notes
> The file signature is unique file identifier helps game engine to auto-detect the file type on load. Most of GR game files have there unique signatures.  

### BeginModel Signature

BeginModel signature is 15 bytes long. Main file sections start right after this signature.

##### Table 3. BeginModel structure
| Length | Type    | Description                                          | Value         |
| :----: | :----   | :--------------------------------------------------- | :------------ |
| 4      | integer | BeginModel signature length. Equal to 11.            | 11            |
| 11     | string  | BeginModel signature: always equal to 'BeginModel.'. | "BeginModel." |

### MaterialList section 

The MaterialList section contains information about object's materials and textures.

##### Table 3. MaterialList section structure
| №     | Section                  | Description         |  Links | 
| :---- | :----------------------- | :------------------ | :-- |    
| **1** | Header                   |                     | see [Table 4](https://github.com/AlexKimov/010Editor-Templates-GR/wiki/CHR-File-Format#table-4-materiallist-header) |
| **2** | Materials subsection     | Object materials    | see [Materials](https://github.com/AlexKimov/010Editor-Templates-GR/wiki/CHR-File-Format#1.1-materials-subsection) |
| **3** | Textures subsection      | Object textures     | see [Textures](https://github.com/AlexKimov/010Editor-Templates-GR/wiki/CHR-File-Format#1.2-textures-subsection) |

#### MaterialList section header

MaterialList section header is 41 bytes long. It is structured as follows:

##### Table 4. MaterialList header
| Length | Type    | Description                                        | Value           |
| :----- | :----   | :------------------------------------------------- | :-------------- |
| 4      | integer | MaterialList section size.                         | variable        |
| 4      | integer | ID                                     | 8               | 
| 4      | integer | "Version." string length. Equal to 8.              | 8               |
| 8      | string  | "Version." string.                                 | "Version."      | 
| 4      | integer | Version value.                                     | 3                | 
| 4      | integer | "MaterialList." string length. Equal to 11.        | 13              | 
| 13     | string  | "MaterialList." string.                            | "MaterialList." | 

#### 1.1 Materials subsection

##### Table 5. Materials subsection structure
| Length   | Type    | Description                   | Links |
| :------- | :----   | :---------------------------- | :--- | 
| 4        | integer | Materials Count        | |
| variable | array   | Materials Array        | see [Table 6](https://github.com/AlexKimov/010Editor-Templates-GR/wiki/CHR-File-Format#table-6-materials-array) |

Materials Array is an array, repeated for the Object materials count. It is as follows:

##### Table 6. Materials Array
| Section             | Links |
| :------------------ | :--- | 
| Header              | see [Table 7](https://github.com/AlexKimov/010Editor-Templates-GR/wiki/CHR-File-Format#table-7-header) |
| Material properties | see [Table 8](https://github.com/AlexKimov/010Editor-Templates-GR/wiki/CHR-File-Format#table-8-material-properties) |

Materials Array Header is variable in length. It is structured as follows: 

##### Table 7. Header
| Length   | Type    | Description                                        | Value           |
| :------- | :----   | :------------------------------------------------- | :-------------- |
| 4        | integer | Section size.                                      |                 |
| 4        | integer | ID value.                                     | 8                | 
| 4        | integer | "Version." string length. Equal to 8.              | 8               |
| 8        | string  | "Version." string.                                 | "Version."      | 
| 4        | integer | Version value.                                     | 3                | 
| 4        | integer | Material Name string length.                       |                 |
| variable | string  | Material Name string.                              |                 | 

##### Table 8. Material properties
| Length | Type    | 3dsMax type | Description                                        | Value |
| :----- | :----   | :-- | :------------------------------------------------- | :---- |
| 4      | float   | integer | Opacity (0-100)                                           |  0..1  |
| 4      | integer   | integer |  Faceted                                           | 0 - on, 3 - unset  |
| **Ambient Color Map values**                                                     | 0..1  |
| 4      | float   | integer |  Red (0-255)                                               | 0..1   | 
| 4      | float   | integer |  Green (0-255)                                                | 0..1   | 
| 4      | float   | integer |  Blue (0-255)                                                  | 0..1   | 
| 4      | float   |       | Unknown constant                                   | 1  |  
| **Diffuse Color Map values**                                                     | 0..1   | 
| 4      | float   | integer |  Red (0-255)                                                  | 0..1   | 
| 4      | float   | integer  |  Green (0-255)                                                | 0..1    | 
| 4      | float   | integer  |  Blue (0-255)                                                  | 0..1   | 
| 4      | float   |  |     | Unknown constant                                    | 1  |    
| **Specular Color Map values**                                                    | 0..1   |
| 4      | float   | integer |  Red  (0-255)                                               | 0..1   | 
| 4      | float   | integer |  Green (0-255)                                              | 0..1   | 
| 4      | float   | integer |  Blue (0-255)                                               | 0..1   | 
| 4      | float |  |  Unknown constant                                       | 1  |   
| 4      | float | integer |  Specular level                                     | 0..1  |
| 1      | integer  | integer |  2-Side                                               | 0 - off, 1 - on  |

#### 1.2 Textures subsection

##### Table 9. Textures subsection structure
| №  | Length   | Type    | Description                | Links |
| :-- | :------- | :----   | :------------------------- | :--- |
| **1** | 4        | integer | Textures count      |  |
| **2** | variable | array   | Textures Array List | see [Table ](https://github.com/AlexKimov/010Editor-Templates-GR/wiki/CHR-File-Format#table-10-textures-array) |

Textures Array is an array, repeated for the Object textures count. It is as follows:

##### Table 10. Textures Array
| № | Section             | Links |
| :-- | :------------------ | :--- |
| **1** | Header              | see [Table 11](https://github.com/AlexKimov/010Editor-Templates-GR/wiki/CHR-File-Format#table-11-header) |
| **2** | Texture properties  | see [Table 12](https://github.com/AlexKimov/010Editor-Templates-GR/wiki/CHR-File-Format#table-12-texture-properties) |

Textures Array Header is variable in length. It is structured as follows: 

##### Table 11. Header
| № | Length   | Type    | Description                                        | Value        |
| :-- | :------- | :----   | :------------------------------------------------- | :----------- |
| **1** | 4        | integer | Section size.                                      |              |
| **2** | 4        | integer | ID                                     | 38             | 
| **3** | 4        | integer | "Version." string length. Equal to 8.              | 8            |
| **4** | 8        | string  | "Version." string.                                 | "Version."   | 
| **5** | 4        | integer | Version value.                                     |  2            | 
| **6** | 4        | integer | Texture Name string length.                        |              |
| **7** |  | string  | Texture Name string.                               |              | 

##### Table 12. Texture properties
| № |  Length   | Type    | 3Ds Max type |  Description                    | Value |
| :-- | :-----   | :----   | :--- | :----------------------------- | :-- |
| **1**  | 1        | byte    | | Unknown constant.                | 0  |
| **2**  | 4        | integer | | The Length of the filename string. |   |
| **3**  |  | string  | | Texture filename.              |  | 
| **4**  | 4        | integer | integer | Advanced transparency type.    | 0 - subtractive, 2 - additive, 3 - filter |
| **5**  | 4        | integer | integer | Tiled                          | 1 - u tiled only, 2 - v tiled only, 3 - none |                                                 
| **6**  | 4        | float   | integer | Self-illumination (0-100)             | 0..1  | 

### GeometryList section 

##### Table 13. GeometryList section structure
| №     | Type    | Section                  | Links | 
| :---- | :-- | :-----------------------  | :-- |   
| **1** |  | Header                   | see [Table 13](https://github.com/AlexKimov/010Editor-Templates-GR/wiki/CHR-File-Format#table-13-geometrylist-section-header) |
| **2** | integer | Object Count          |  |
| **3** | array  | Objects array    | see [Table 14](https://github.com/AlexKimov/010Editor-Templates-GR/wiki/CHR-File-Format#table-14-objects-array-structure) |

#### GeometryList section header

GeometryList section header is 41 bytes long.

##### Table 14. GeometryList section header
| Length | Type    | Description                                         | Value         |
| :----- | :------ | :-------------------------------------------------- | :------------ |
| 4      | integer | GeometryList section size.                          |               |
| 4      | integer | ID                                      | 7               |
| 4      | integer | "Version." string length. Equal to 8.               | 8             |
| 8      | string  | "Version." string.                                  | Version.      |
| 4      | integer | Version value.                                      | 1              |
| 4      | integer | "GeometryList." string length. Equal to 11.         | 11            |
| 13     | string  | "GeometryList." string.                             | GeometryList. |

Objects array is an array, repeated for the Object count. It contains information about verticies coordinates, texture coordinates, face and texture indexes, normals and texture color map. *Object itself it is a group of separated 3d models stored in an array.*

##### Table 15. Objects array structure
| Length   | Type    | Description                | Links |
| :------- | :----   | :------------------------- | :-- |
| variable |         | Header                     | see [Table 16](https://github.com/AlexKimov/010Editor-Templates-GR/wiki/CHR-File-Format#table-16-header) | 
| 2        | integer | Unknown const           | 0  |
| 4        | integer | Vertex Count               |  |
| variable | array   | Vertex array               | see [Table 17](https://github.com/AlexKimov/010Editor-Templates-GR/wiki/CHR-File-Format#table-17-vertex-array-structure) |
| 4        | integer | 3D models count        |  | 
| variable | array   | Models array | see [Table 18](https://github.com/AlexKimov/010Editor-Templates-GR/wiki/CHR-File-Format#table-18-objects-data-array-structure) | 

##### Table 16. Header
| Length   | Type    | Description                                        | Value           |
| :------- | :----   | :------------------------------------------------- | :-------------- |
| 4        | integer | Section size.                                      |                 |
| 4        | integer | ID.                                     | 4                | 
| 4        | integer | "Version." string length.            | 8               |
| 8        | string  | "Version." string.                                 | "Version."      | 
| 4        | integer | Version value.                                     | 8                | 
| 4        | integer | Object Name string length.                         |                 |
| variable | string  | Object Name string.                                |                 |

*Vertex array* is an array, repeated for the Vertex Count. It contains information about verticies coordinates. It is as follows:

##### Table 17. Vertex array structure
| Length | Type   | 3ds Max type | Description   |
| :----- | :----  | :-- | :------------ | 
| 4      | float  | float | X coordinate  |
| 4      | float  | float | Y coordinate  |
| 4      | float  | float | Z coordinate  |

*Models array* is an array, repeated for the *3D models Count*. It contains information about texture coordinates, face and texture indexes, normals and color map. It is as follows:

##### Table 18. Models array structure
| Length   | Type    | 3ds Max type | Description                | Value        | Links |
| :------- | :----   | :------ | :------------------------- | :----------- | :-- |
| **Properties** | |
| 1 | integer |  | Unknown const | 1 | |   
| 1 | integer | integer | DetailedDarkmap | 0 - off, 1 - on | |   
| 1 | integer | integer | DetailTexture | 0 - off, 1 - on |  |  
| 4 | integer | integer | Index of a material | |   | 
| 1 | integer | | isTextured | 0 - no, 1 - yes |  | 
| **if isTextured > 0 then there is one more variable** |  |
| 4 | integer | integer | Index of a texture | |  |
| **if isTextured > 0 and DetailTexture > 0 there is one more variable** | 
| 4 | integer | integer | Index of a DetailTexture | |  |  
|**MAPs, If value is 4294967295 then it means empty value** | 
| 4 | integer | integer | Unknown variable   |  |  | 
| 4 | integer | integer | SelfIlluminationMap Index | |   | 
| 4 | integer | integer | SpecularMap Index | |  |
| 4 | integer | integer | BumpMap Index | |    |
| 4 | integer | integer | ReflectionMap Index | |  |
| 4 | integer | | MapCount | |  |
| 4 | integer | integer | Faces Count | | |
|  | array | | Normals1 | see [Table 19](https://github.com/AlexKimov/010Editor-Templates-GR/wiki/CHR-File-Format#table-19-normals1-array) | 
|  | array | | Face indexes  | see [Table 20](https://github.com/AlexKimov/010Editor-Templates-GR/wiki/CHR-File-Format#table-20-face-indexes-array) |
|  | array | | Texture indexes | see [Table 21](https://github.com/AlexKimov/010Editor-Templates-GR/wiki/CHR-File-Format#table-21-texture-indexes-array) | 
| 4 | integer | integer | Vertex Count | | 
| 4 | integer | integer | Texture Count | | 
|  | array | | Normals2 | see [Table 22](https://github.com/AlexKimov/010Editor-Templates-GR/wiki/CHR-File-Format#table-22-normals2-array) |  
| If Texture Count > 0 then there is an array of the Texture coordinates |
|  | array | |  Texture coordinates | see [Table 23](https://github.com/AlexKimov/010Editor-Templates-GR/wiki/CHR-File-Format#table-23-texture-coordinates-array) | 
|  | array | |  Color map | see [Table 24](https://github.com/AlexKimov/010Editor-Templates-GR/wiki/CHR-File-Format#table-24-color-map-array) | 

**Normals1 array** is an array, repeated for the *Face Count*. It contains information about normals coordinates. 

##### Table 19. Normals1 array
| Length   | 3ds Max type | Type    | Description                                        | 
| :------- | :--- | :----   | :------------------------------------------------- |
| 4 |      float | float  | X coordinate |
| 4 |      float | float  | Y coordinate |
| 4 |      float | float  | Z coordinate |
| 4 |      float | float  | Distance from model origin to face, sign defines direction of normal vector |

**Face indexes array** is an array, repeated for the *Face Count*. It contains information about face indexes of a *triangle polygon*. 

##### Table 20. Face indexes array
| Length   | 3ds Max type | Type    | Description                                        | 
| :------- | :---- | :----   | :------------------------------------------------- |
| 2 | integer | integer | First point index |
| 2 | integer | integer  | Second point index |
| 2 | integer | integer | Third point index |

**Texture indexes array** is an array, repeated for the *Face Count*. It contains information about texture indexes of a *triangle polygon*.  

##### Table 21. Texture indexes array
| Length   | 3ds Max type | Type    | Description                                        | 
| :------- | :---- | :----   | :------------------------------------------------- | 
| 2 | integer | integer  | First point index |
| 2 | integer | integer  | Second point index |
| 2 | integer | integer  | Third point index |

**???** **Normals2 array** is an array, repeated for the *Vertex Count*. It is another array that contains information about normals coordinates. 

##### Table 22. Normals2 array
| Length   | 3ds Max type | Type    | Description                                        | 
| :------- | :--- | :----   | :------------------------------------------------- | 
| 4 |      float | float   | X |
| 4 |      float | float    | Y |
| 4 |      float | float    | Z |

**Texture coordinates array** is an array, repeated for the *(Vertex Count)\*(TextureCount)*. It contains information about Texture coordinates. 

##### Table 23. Texture coordinates array
| Length   | 3ds Max type |Type    | Description                                        | 
| :------- | :-- | :----   | :------------------------------------------------- | 
| 4 |      float |      float    | U |
| 4 |      float |      float    | V |

**Color map array** is an array, repeated for the *Vertex Count*. It contains information about color map, which applied on a faces without a texture assigned. 

##### Table 24. Color map array
| №   | Length   | Type  | 3Ds Max type | Description      | Value | 
| :--- | :------- | :---- | :---  | :--------------- | :---- | 
| **1** | 4 |      float | integer  | Red (0..255) | 0..1 |
| **2** | 4 |      float | integer   | Green (0..255) | 0..1 |  
| **3** | 4 |      float | integer   | Blue (0..255) | 0..1 |
| **4** | 4 |      float | integer   | Unknown const | 1 |

#### Points subsection

##### Table 25. Points subsection structure
| №   | Length   | Type   | Description      | Links | 
| :--- | :------- | :----  | :--------------- | :-- | 
| **1** | 4 |  integer | Points Count |  |
| **2** |  |     array integer   | Point array | see [Table 26]() |

**Points array** is an array, repeated for the *Points Count*. It contains information about tagged helper points (e.g. ^leftwheel#anchor will be leftwheelanchor in the file) grouped with the object. It is as follows:

##### Table 26. Points array
| №   | Length   | Type  |  Description      | Links | 
| :--- | :------- | :----  | :--------------- | :-- | 
| **1** | 4 |  integer | Points Count |  |
| **2** | 4 |      integer   | Point Name length |  |
| **3** |  |      string   | Point Name | see [Table 27]() |
| **4** |  |       |  Transformation matrix | see [Table]() |

##### Table 27. Points names format
| №   | Name  | Name (in the file) | Description |
| :--- | :------- | :--- | :--- |
| **1** | ^leftwheel#anchor | leftwheelanchor | left wheels point |
| **2** | ^rightwheel#anchor | rightwheelanchor | right wheels point |
| **3** | ^eject# | eject | eject point |
| **3** | ^seat# | seat | seat place |
| **4** | ^bodyanchor# | bodyanchor | suspension top point |
| **5** | ^trackanchor# | trackanchor | suspension bottom point |
| **6** | ^contactpoint# | contactpoint | track attachment point |
| **7** | ^WeaponFX | WeaponFX | muzzle flash point |
| **7** | ^[d0]*specialeffectname* | [d0]*specialeffectname* | special effect point name, it spawn effects when a vehicle is destroyed |

#### Collision objects subsection

##### Table 28. Collision objects subsection structure
| №   | Length   | Type  |   Description      | Links | 
| :--- | :------- | :----  | :--------------- | :-- | 
| **1** | 4 |  integer | Vertices Count |  |
| **2** |  |  array | Vertices array | see [Table 29]() |
| **3** | 4 |  integer | Faces Count |  |
| **4** |  |  array | Normals array | see [Table 30]() |

**Vertices array** is an array, repeated for the *Vertices Count *.

##### Table 29. Vertices array
| №   | Length   | Type   | Description      |  
| :--- | :------- | :----  | :--------------- |
| **1** | 4 |      float  | X |
| **2** | 4 |      float  | Y |
| **3** | 4 |      float  | Z |

**Normals array** is an array, repeated for the *Faces Count*.

##### Table 30. Normals array
| №   | Length   | Type   | Description      |
| :--- | :------- | :----  | :--------------- | 
| **1** | 4 |      float  | X coordinate |
| **2** | 4 |      float  | Y coordinate |
| **3** | 4 |      float  | Z coordinate |
| **4** | 4 |      float  | Distance from model origin to face, sign defines direction of normal vector |

#### Objects subsection

##### Table 31. Objects subsection structure
| №   | Length   | Type   | Description      | Links | 
| :--- | :------- | :----  | :--------------- | :-- | 
| **1** | 4 |  integer | Objects Count |  |
| **2** | 4 |  integer | Objects array, repeated for the *Objects Count*| see [Table 32]()  |

##### Table 32. Objects array structure
| №   | Length   | Type   | Description      | Links | 
| :--- | :------- | :----  | :--------------- | :-- | 
| **1** | 4 |  integer | Polygons Count |  |
| **2** | 4 |  integer | Polygons array, repeated for the *Polygons Count* | see [Table 33]() |
| **3** | 4 |  integer | Objects Count |  |
| **4** | 4 |  integer | non-rendered objects array, repeated for the Objects Count | see [Table 35]() |

##### Table 33. Polygons array
| №   | Length   | Type  |  Description      | Links | 
| :--- | :------- | :----  | :--------------- | :-- | 
| **1** | 4 |  integer | Polygon Name Length |  |
| **2** |  |  string | Polygon Name string |  |
| **3** | 1 |  integer | Polygon properties | 2 - non colidable 2d, 10 - non colidable 3d 26 - 3 |
| **4** | 1 |  integer | Carving Boundary | 1 - Carving Boundary  2 - cannot carve |
| **5** | 1 |  integer | Unknown constant | 0 |
| **6** | 1 |  integer |  Unknown constant |  |
| **7** |  |   |  Surface property | see [Table 34]()  |

##### Table 34. Surface property types
| №   | Name  |
| :--- | :------- |
| **1** | Carpet |
| **2** | Concrete |
| **3** | Wood |
| **4** | Metal |
| **5** | Asphalt |
| **6** | Sand |
| **7** | LowGrass |
| **8** | HighGrass |
| **9** | Puddle |
| **10** | Water |
| **11** | Drywall |
| **12** | ThinMetal |
| **13** | ThickMetal |
| **14** | MetalGasTank |
| **15** | SteamPipe |
| **16** | ElectricalPanel |
| **17** | Snow |
| **18** | SafetyGlass |
| **19** | BulletResistantGlass |
| **20** | Ice |
| **21** | Mud |
| **22** | Glass |
| **23** | Foliage|
| **24** | Gravel |
| **25** | GlassShards |
| **26** | DeepSand |
| **27** | BakedClay |

##### Table 35. non-rendered objects array structure
| №   | Length   | Type    | Description      | Links | 
| :--- | :------- | :----  | :--------------- | :-- |
| **1** | 4 |  integer | Polygon properties |  see [Table 36]()  |
| **1** | 4 |  integer | Face count |   |
| **2** | 4 |  integer | Face indexes array, repeated for the Face count |  see [Table 37]()  |

##### Table 36. Polygon properties
| №   | Length   | Type    | Description      | Links | 
| :--- | :------- | :----  | :--------------- | :-- | 
| **1** | 4 |  integer | Polygon Name Length |  |
| **2** |  |  string | Polygon Name string |  |
| **3** | 1 |  integer | Properties | 2 - non colidable 2d, 10 - non colidable 3d 26 - 3 |
| **4** | 1 |  integer | Carving Boundary | 1 - Carving Boundary  2 - cannot carve |
| **5** | 1 |  integer | Unknown constant | 0 |
| **6** | 1 |  integer |  Unknown constant |  |
| **7** |  |   |  Surface property | see [Table 34]()  |

##### Table 37. Face indexes array
| №   | Length   | Type    | Description      | 
| :--- | :------- | :----  | :--------------- |
| **1** | 2 |  integer  | First point index |
| **2** | 2 | integer  | Second point index |
| **3** | 2 |  integer  | Third point index |
| **4** | 2 |  integer  | Unknown variable |

### EndModel Signature

EndModel signature is 13 bytes long.

##### Table 38
| Length | Description                                      |
| :----: | :----------------------------------------------: | 
| 4      | EndModel signature length. Equal to 9.           | 
| 9      | EndModel signature: always equal to 'EndModel'.  | 

### 3. ObjectList section 

##### Table 39. ObjectList section structure
| №     | Length | Type | Section                  | Description         | 
| :---- | :-- | :-- | :----------------------- | :------------------ |    
| **1** | |    | Header                   |                     |
| **2** | 4 | integer | Root nodes count      | Root nodes count. It is equal 1 always.    |
| **2** |  |  | Root Node Header         | Objects hierarchy   |
| **3** | |     | Nodes array              | Objects hierarchy   | 

##### Table 39. Header structure
| Length | Type | Description                                         |
| :----: | :-- | :-------------------------------------------------: | 
| 4      | integer | ObjectListList section size.                        | 
| 4      | integer | MN - unknown value.                                 | 
| 4      | integer | "Version." string length. Equal to 8.               | 
| 8      | string | "Version." string.                                  | 
| 4      | integer | Version value.                                      | 
| 4      | integer | "ObjectList." string length. Equal to 11.           | 
| 11     | string | "ObjectList." string.                               |

##### Table 40. Root node Header structure
| Length | Description                                         |
| :----: | :-------------------------------------------------: | 
| 4      | Section size.                        | 
| 4      | Node type ID                                 | 
| 4      | "Version." string length.               | 
| 8      | "Version." string.                                  | 
| 4      | Version value.                                      | 
| 4      | Root node Name string length.           | 
| 11     | Root node Name string.                               |

##### Table 41. Nodes array structure
| №     | Section                  | Description         | 
| :---- | :----------------------- | :------------------ |    
| **1** | Node Header              |                     |
| **2** | Node properties                     | Node properties    | 

##### Table . Node Header structure
| Length | Description                                         |
| :----: | :-------------------------------------------------: | 
| 4      | Section size.                        | 
| 4      | Node type ID                                 | 
| 4      | "Version." string length.               | 
| 8      | "Version." string.                                  | 
| 4      | Version value.                                      | 
| 4      | Node Name string length.           | 
| 11     | Node Name string.                               |

Node properties is based on Node type.

##### Table 42. Node types
| №     | ID | Type                 | Description         | 
| :---- | :-- | :------------------- | :------------------ | 
| **1** | 46 | Helper Point node |  |
| **2** | 47 | Group node |  |
| **3** | 48 | Billboard node |  |
| **4** | 49 | LOD node |  |
| **5** | 50 | Animation node |  |
| **6** | 51 | Particle node |  |
| **7** | 52 | Forest node |  |
| **8** | 53 | Light node |  |

##### Table . Empty node properties
| Length   | Type    | Description                        | Value        |
| :------- | :----   | :--------------------------------- | :----------- |
| 4      | byte | Empty node           |  0 | 

##### Table 43. Group node properties
| Length   | Type    | Description                        | Value        |
| :------- | :----   | :--------------------------------- | :----------- |
| 4      | integer | Node Name string length.           | 
|      | string | Node Name string.                               |
|  48    | | Transformation matrix                               |
|  4    | integer | Child nodes Count                                |
|  48    | array | Child Nodes array |

##### Table 44. Light node properties
| Length   | Type    | Description                        | Value        |
| :------- | :----   | :--------------------------------- | :----------- |
|  48    | | Transformation matrix                               |
| 4      | integer | Unknown variable          | | 
| 4      | integer | Unknown variable            |  | 
| 4      | integer | Unknown variable          | | 
| 4      | integer |Unknown variable            | | 
| 4      | float |Unknown variable            | | 
| 4      | float |Unknown variable            | | 
| 4      | float |Unknown variable            | | 
| 4      | float |Unknown variable            | | 
| 4      | float |Unknown variable            | | 
| 4      | float |Unknown variable            | | 
| 4      | float |Unknown variable            | | 
| 4      | float |Unknown variable            | | 
| 4      | float |Unknown variable            | | 
| 4      | float |Unknown variable            | | 
| 4      | float |Unknown variable            | | 
| 4      | float |Unknown variable            | | 
| 4      | float |Unknown variable            | | 
| 4      | float |Unknown variable            | |
| 1     | byte |Unknown variable            | |     
|  4    | integer | Child nodes Count                               |
|     | array | Child Nodes array |

##### Table 45. Forest node properties
| Length   | Type    | Description                        | Value        |
| :------- | :----   | :--------------------------------- | :----------- |
| 4      | integer | Node Name string length.           | |
|      | string | Node Name string.                               |
|  48    | | Transformation matrix                               |
|FOREST SQUARE |
| 4      | float | X          | |
| 4      | float | Y           | |
| 4      | float | Z           |  |
| 4      | float | X          | |
| 4      | float | Y           | |
| 4      | float | Z           |  |
| 4      | integer | GroupsCount           | | 
| |
|FOREST SQUARE |
| 4      | float | X          | |
| 4      | float | Y           | |
| 4      | float | Z           |  |
| 4      | float | X          | |
| 4      | float | Y           | |
| 4      | float | Z           |  |
| 4      | integer | GroupsCount           | | 
|  48    | | Transformation matrix                               |
| 4      | integer | LODModelNameCount          | |
|     |
| 4      | integer | Node Name string length.           | |
|      | string | Node Name string.                               |
| 4      | integer | LODE Switch Distance          | |
|  4    | integer | Child nodes Count                               |
|      | array | Child Nodes array |

##### Table 46. Animation node properties
| Length   | Type    | Description                        | Value        |
| :------- | :----   | :--------------------------------- | :----------- |
| 4      | integer | Node Name string length.           | 
|      | string | Node Name string.                               |
|  48    | | Transformation matrix                               |
|        |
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
| 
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
|                            |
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
|  4    | integer | Child nodes Count                               |
|      | array | Child Nodes array |

##### Table 47. Particle node properties
| Length   | Type    | Description                        | Value        |
| :------- | :----   | :--------------------------------- | :----------- |
|  48    | | Transformation matrix
| |                               |
| 1 | byte | Unknown variable | |
| 4 | integer | SpawnOnDeath | 1 - on, 0 - off |
| 4 | integer | Unknown variable | |
| 4 | float | Unknown variable | |
| 4 | float | Unknown variable | |
| 4 | float | Unknown variable | |
| 4 | float | Unknown variable | |
| 4 | float | Unknown variable | |
| 1 | byte | Unknown variable | |
| 1 | byte | Unknown variable | |
| 4 | integer | Unknown variable | |
| 1 | byte | Unknown variable | |
| 4 | integer | Particle System Type | 0 - Blizzard, 1 - Snow, 2 - Spray, 3 - SuperSpray, 4 - PArray, 5 - PCloud |
| Properties String |
| 4 | integer | Properties Strings Length | |
| 4 | string | Properties Strings | |
| Emitter Size |
| 4 | float | Length | |
| 4 | float | Width | |
| 4 | float | Height | 0 - 2D, >0 - 3D |
| PARTICLE MOTION |
| 4 | float | Particle Speed| |
| 4 | float | Particle Speed Variation | |
| PARTICLE Size |
| 4 | float | GrowFor| |
| 4 | float | FadeFor | | 
| 4 | FLOAT | Unknown variable | | 
| 4 | FLOAT | Unknown variable | | 
| PARTICLE TIMING |
| 4 | float | Life | |
| 4 | float | Life Variation | |   
| PARTICLE SIZE |
| 4 | float | Particle Size| |
| 4 | float | Particle Size Variation | |  
| PARTICLE QUANTITY |
| 4 | float | Use Rate | |
| 4 | float | Use Total | |  
| Spin Axis Control |
| 4 | float | SpinAxisControlType | 0 - Random, 2- user defined |
| 4 | float | XAxis | |  
| 4 | float | YAxis | |
| 4 | float | ZAxis | |
| 4 | float | Variation | |     
| 4 | FLOAT | Unknown variable | | 
| 4 | FLOAT | Unknown variable | |   
| PARTICLE FORMATION |
| 4 | float | OffAxis | | 
| 4 | float | Spread | | 
| 4 | float | OffPlane | | 
| 4 | float | Spread | | 
|  |
| 4 | float | Unknown variable | | 
| 4 | float | Unknown variable | |
| 4 | float | Unknown variable | | 
| 4 | float | Unknown variable | |
| 4 | integer | Unknown variable | | 
| 4 | float | Unknown variable | | 
| 4 | float | Unknown variable | |
| 4 | float | Unknown variable | | 
| 4 | float | Unknown variable | | 
| Spin Speed Controls | 
| 4 | float | SpinTime | | 
| 4 | float | SpinTimeVariation | |
| 4 | float | Phase | | 
| 4 | float | PhaseVariation | |       
| |
| 4 | integer | particle Type | 0 - , 2 - object fragments | 
| 4 | integer | Spawn Type | 0 - , 2 - instanced geometry | 
| |   
| 4 | integer | Spawns | | 
| 4 | integer | Unknown variable | |
| 4 | float | Unknown variable | |
| 4 | float | Unknown variable | |
| PARTICLE TIMING | 
| 4 | float | EmiStart | | 
| 4 | float | EmiStop | | 
| |   
| 4 | integer | Unknown variable | |   
| 4 | integer | UseTotal | |
| 4 | byte | isTextured | |
| if (isTextured) two more vars |  
| 4 | integer | Length | | 
| 4 | string | Properties string | | 
| |
| 4 | float | Unknown variable | | 
| 4 | float | Unknown variable | |
| 4 | float | Unknown variable | | 
| 4 | float | Unknown variable | |
| 4 | float | Unknown variable | | 
| 4 | float | Unknown variable | |
| 4 | float | Unknown variable | | 
| 4 | float | Unknown variable | |
| 4 | float | Unknown variable | | 
| 4 | float | Unknown variable | |
| 4 | float | Unknown variable | | 
| 4 | float | Unknown variable | |
| 4 | float | Unknown variable | |
| 4 | integer | Unknown variable  | | 
|  |  | Header  | |    
| 4 | integer | Object Properties String Length | | 
| 4 | string | Object Properties string | |  
| 48 | | Transformation matrix  | |   
| 4 | integer | Unknown variable  | | 
|  |  | Header  | |  
| 1 | byte | Unknown variable | |   
| |
| 4 | integer | Dynamics Type  | 2 - Pbomb (Parray) |     
| 4 | float | Duration | | 
| 4 | float | Strength | |
| 4 | float | Strength | | 
| 4 | integer | ExplosionType | 2 - Eponential |
| 4 | float | X | | 
| 4 | float | Y | |
| 4 | float | Z | | 
| 4 | float | Unknown variable | |
| 4 | float | Unknown variable | |
| 4 | float | Unknown variable | |
| 4 | float | Blast Symmetry | 1 - cylindrical |
| 4 | float | Start Time | |
| 4 | float | Chaos | |
|  4    | integer | Child nodes Count |
|      | array | Child Nodes array |

Transformation matrix is the same one from 3ds Max. Points Array is an array, repeated for the Points Count.

##### Table 20. Transformation matrix
| Length   | Type    | Description                | 
| :------- | :------ | :------------------------- |
| **X Axis** |
| 4  | float | X |
| 4  | float | y |
| 4  | float | z |
| **Y Axis** |
| 4  | float | X |
| 4  | float | y |
| 4  | float | z |
| **Z Axis** |
| 4  | float | X |
| 4  | float | y |
| 4  | float | z |
| **Position** |
| 4  | float | X |
| 4  | float | y |
| 4  | float | z |
        

### EndPOB Signature

EndPOB signature is 39 bytes long.

##### Table 
| Length | Description                                    |
| :----: | :--------------------------------------------: | 
| 4      | EndPOB signature length. Equal to 7.           | 
| 7      | EndPOB signature: always equal to 'EndPOB'.    | 

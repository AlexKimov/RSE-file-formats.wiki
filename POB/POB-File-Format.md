# Unofficial POB File Format description

###### Date: 2017.01 | Version: 0.5

**Glossary**
    
    GR - Ghost Recon,
    GRE - Ghost Recon engine
    RSB - Red Storm Bitmap

## Table of contents

**1.**  [Introduction](https://github.com/AlexKimov/010Editor-Templates-GR/wiki/POB-File-Format#introduction)

**2.**  [Overview](https://github.com/AlexKimov/010Editor-Templates-GR/wiki/POB-File-Format#overview)

**3.**  [Sections](https://github.com/AlexKimov/010Editor-Templates-GR/wiki/POB-File-Format#sections)

  **3.1** [File Header](https://github.com/AlexKimov/010Editor-Templates-GR/wiki/POB-File-Format#file-header) 

  **3.2** [MaterialList Section](https://github.com/AlexKimov/010Editor-Templates-GR/wiki/POB-File-Format#materiallist-section) 

  **3.3** [GeometryList Section](https://github.com/AlexKimov/010Editor-Templates-GR/wiki/POB-File-Format#geometrylist-section)


## Introduction
This document describes the structure of the POB file format used by the **GRE** (Ghost Recon engine). **GR** (Ghost Recon) game **POB** files are stored in "Model" folder and has an extension of ".pob". 

## Overview
The **POB** file contains the information about static, dynamic (animated) and moving in-game 3D objects: vehicles, aviation, military equipment, effect particles. For example, tanks or helicopters, guns, boats and explosion effects are stored in this type of game files. **POB** includes information about materials, textures, 3d geometry, and additional data for a game engine, such as object tagging. **POB** file can store only one tagged in-game object, e.g. one tank T82 or one machinegun. You can create **POB** files with official developer plugin for 3DS MAX 3-5 version. 

##### Notes
> Despite they are similar, there is a difference between **POB** and QOB game file types. The main one is that QOB files doesn't support object tagging.

### Overall file structure

The **POB** file format is divided into four major sections and three signatures between theme as shown in the POB file structure. 

##### Table 1. POB file structure
| №     | Section                   | Description                        | 
| :---- | :------------------------ | :--------------------------------- |    
| **1** | 0. File Header Section    | File header                        |
| **2** | BeginModel Signature      | -                                  | 
| **3** | 1. MaterialList Section   | Materials and textures information |
| **4** | 2. GeometryList Section   | Geometry objects data              | 
| **5** | EndModel Signature        |  -                                 |
| **6** | 3. ObjectList Section     | Objects (nodes) hierarchy          |
| **7** | EndPOB signature          | -                                  |

##### Notes
> The file header has a fixed length; the other three sections are variable in length.


## Sections
<a name="fileheader"/>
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

<a name="beginmodel"/>
### BeginModel Signature

BeginModel signature is 15 bytes long. Main file sections start right after this signature.

##### Table 3. BeginModel structure
| Length | Type    | Description                                          | Value         |
| :----: | :----   | :--------------------------------------------------- | :------------ |
| 4      | integer | BeginModel signature length. Equal to 11.            | 11            |
| 11     | string  | BeginModel signature: always equal to 'BeginModel.'. | "BeginModel." |

<a name="materiallist"/>
### 1. MaterialList section 

##### Table 4. MaterialList section structure
| №     | Section                  | Description         | 
| :---- | :----------------------- | :------------------ |    
| **1** | Header                   |                     |
| **2** | Materials subsection     | Object materials    | 
| **3** | Textures subsection      | Object textures     | 

#### MaterialList section header

MaterialList section header is 41 bytes long.

##### Table 5. MaterialList section structure
| Length | Type    | Description                                        | Value           |
| :----- | :----   | :------------------------------------------------- | :-------------- |
| 4      | integer | MaterialList section size.                         | variable        |
| 4      | integer | mn - unknown value.                                | variable        | 
| 4      | integer | "Version." string length. Equal to 8.              | 8               |
| 8      | string  | "Version." string.                                 | "Version."      | 
| 4      | integer | Version value.                                     | variable        | 
| 4      | integer | "MaterialList." string length. Equal to 11.        | 13              | 
| 13     | string  | "MaterialList." string.                            | "MaterialList." | 

#### 1.1 Materials subsection

##### Table 6. Materials subsection structure
| Length   | Type    | Description                   | 
| :------- | :----   | :---------------------------- | 
| 4        | integer | Object materials count        | 
| variable | array   | Object materials Array        | 

Object materials Array is a array, repeated for the Object materials count. It is as follows:

##### Table 7. Object materials Array
| Section             | 
| :------------------ | 
| Header              | 
| Material properties | 

##### Table 8. Header
| Length   | Type    | Description                                        | Value           |
| :------- | :----   | :------------------------------------------------- | :-------------- |
| 4        | integer | Section size.                                      |                 |
| 4        | integer | mn - unknown value.                                |                 | 
| 4        | integer | "Version." string length. Equal to 8.              | 8               |
| 8        | string  | "Version." string.                                 | "Version."      | 
| 4        | integer | Version value.                                     |                 | 
| 4        | integer | Material Name string length.                       |                 |
| variable | string  | Material Name string.                              |                 | 

##### Table 9. Material properties
| Length | Type    | Description                                        |
| :----- | :----   | :------------------------------------------------- |
| 4      | float   | Material opacity                  .                | 
| 4      | float   | Faceted                                            | 
| Ambient Color Map                                                     |
| 4      | float   | Red                                                | 
| 4      | float   | Green                                              | 
| 4      | float   | Blue                                               | 
| 4      | MN      | Unknown Value                                      |  
| Diffuse Color Map                                                     | 
| 4      | float   | Red                                                | 
| 4      | float   | Green                                              | 
| 4      | float   | Blue                                               | 
| 4      | MN      | Unknown Value                                      |    
| Specular Color Map                                                    |
| 4      | float   | Red                                                | 
| 4      | float   | Green                                              | 
| 4      | float   | Blue                                               | 
| 4      | MN      | Unknown Value                                      |    
| 4      | integer | Specular level                                     |
| 1      | string  | 2-Side                                             | 

#### 1.2 Textures subsection

##### Table 10. Textures subsection structure
| Length   | Type    | Description                | 
| :------- | :----   | :------------------------- | 
| 4        | integer | Object textures count      | 
| variable | array   | Object textures Array List | 

Object textures Array is a array, repeated for the Object textures count. It is as follows:

##### Table 11. Object materials Array
| Size | Section             | 
| :--  | :------------------ | 
|      | Header              |
| 12   | Texture properties  | 

##### Table 12. Header
| Length   | Type    | Description                                        | Value        |
| :------- | :----   | :------------------------------------------------- | :----------- |
| 4        | integer | Section size.                                      |              |
| 4        | integer | mn - unknown value.                                |              | 
| 4        | integer | "Version." string length. Equal to 8.              | 8            |
| 8        | string  | "Version." string.                                 | "Version."   | 
| 4        | integer | Version value.                                     |              | 
| 4        | integer | Texture Name string length.                        |              |
| variable | string  | Texture Name string.                               |              | 

##### Table 13. Texture properties
| Length   | Type    | Description                    |
| :-----   | :----   | :----------------------------- |
| 1        | byte    |  Unknown value.                |
| Texture filename                                    |
| 4        | integer | Length of the filename string. |
| variable | string  | Texture filename.              | 
| 4        | integer | Advanced transparency type.    |
| 4        | integer | Tiled                          |                                                 
| 4        | float   | Self-illumination              | 

### 2. GeometryList section 

##### Table 14. GeometryList section structure
| №     | Section                  | Description           | 
| :---- | :----------------------- | :-------------------- |    
| **1** | Header                   |                       |
| **2** | Geometry data subsection | Object geometry data  | 

#### GeometryList section header

GeometryList section header is 41 bytes long.

##### Table 15. GeometryList section structure
| Length | Type    | Description                                         | Value         |
| :----- | :------ | :-------------------------------------------------- | :------------ |
| 4      | integer | GeometryList section size.                          |               |
| 4      | integer | MN - unknown value.                                 |               |
| 4      | integer | "Version." string length. Equal to 8.               | 8             |
| 8      | string  | "Version." string.                                  | Version.      |
| 4      | integer | Version value.                                      |               |
| 4      | integer | "GeometryList." string length. Equal to 11.         | 11            |
| 13     | string  | "GeometryList." string.                             | GeometryList. |

#### 1.1 Geometry data subsection

##### Table 16. Geometry data subsection structure
| Length   | Type    | Description                   | 
| :------- | :----   | :---------------------------- | 
| 4        | integer | Objects count                 | 
| variable | array   | Object data Array             | 

Object data Array is an array, repeated for the Objects count**. It is as follows:

##### Table 17. Header 1
| Length   | Type    | Description                | 
| :------- | :----   | :------------------------- | 
| variable |         | Header 1                   | 
| variable |         | Header 2                   | 
| variable | array   | Object data                | 

##### Table 18. Header 1
| Length   | Type    | Description                                        | Value           |
| :------- | :----   | :------------------------------------------------- | :-------------- |
| 4        | integer | Section size.                                      |                 |
| 4        | integer | mn - unknown value.                                |                 | 
| 4        | integer | "Version." string length. Equal to 8.              | 8               |
| 8        | string  | "Version." string.                                 | "Version."      | 
| 4        | integer | Version value.                                     |                 | 
| 4        | integer | Object Name string length.                         |                 |
| variable | string  | Object Name string.                                |                 | 

##### Table 19. Header 2
| Length   | Type    | Description                                        | Value           |
| :------- | :----   | :------------------------------------------------- | :-------------- |
| 4        | integer | Section size.                                      |                 |
| 4        | integer | mn - unknown value.                                |                 | 
| 4        | integer | "Version." string length. Equal to 8.              | 8               |
| 8        | string  | "Version." string.                                 | "Version."      | 
| 4        | integer | Version value.                                     |                 | 
| 4        | integer | Object Name string length.                         |                 |
| variable | string  | Object Name string.                                |                 | 

##### Table 20. Object data
| Length   | Type    | Description                                        | Value        |
| :------- | :----   | :------------------------------------------------- | :----------- |
| **Object**                                                                                 |
| 4        | integer | Vertex Count.                                      |              |
|          | array   | Object Vertex Count.                               |              |
| 4        | integer | Number of separate meshes of the object.           |              |
|          | array   | Meshes Array.                                      |              |
| 4        | integer | Number of separate meshes of the object.           |              |
|          | array   | Meshes Array.                                      |              |
| **Tagged points**                                                                          |
| 4        | integer | Count.                                             |              |
|          | array   | Array.                                             |              |
| **Collision data**                                                                         |
| 4        | integer | Count.                                             |              |
|          | array   | Array.                                             |              |
| **Tagging information**                                                                    |
| 4        | integer | Count.                                             |              |
|          | array   | Array.                                             |              |
| 4        | integer | Count.                                             |              |
|          | array   | Array.                                             |              |

##### Table 15. Object array structure
| Length   | Type    | Description                | 
| :------- | :----   | :------------------------- | 
| variable |         | Header                     | 
| 4        | integer | Unknown value              | 
| Object verticies                                | 
| 4        | integer | Vertex Count               |
| variable | array   | Vertex array               |
| Coordinates, normals, indexes, color map data    |
| 4        | integer | Objects Count        | 
| variable | array   | Objects data array | 

##### Table 16. Header
| Length   | Type    | Description                                        | Value           |
| :------- | :----   | :------------------------------------------------- | :-------------- |
| 4        | integer | Section size.                                      |                 |
| 4        | integer | Unknown value.                                     | 4                | 
| 4        | integer | "Version." string length. Equal to 8.              | 8               |
| 8        | string  | "Version." string.                                 | "Version."      | 
| 4        | integer | Version value.                                     | 8                | 
| 4        | integer | Object Name string length.                         |                 |
| variable | string  | Object Name string.                                |                 |

Vertex array is an array, repeated for the Vertex Count. It contains information about verticies coordinates. 

It is as follows:

##### Table 17. Vertex array
| Length | Type   | Description                                        |
| :----- | :----  | :------------------------------------------------- | 
| 4      | float  | X coordinate                                       |
| 4      | float  | Y coordinate                                       |
| 4      | float  | Z coordinate                                       |

*Objects data array* is an array, repeated for the *Objects Count*. It contains information about texture coordinates, face and texture indexes, normals and color map.

It is as follows:

##### Table 18. Objects data array
| Length   | Type    | Description                                        | Value        |
| :------- | :----   | :------------------------------------------------- | :----------- |
| **Properties** |
| 1 | byte | Unknown variable | 1 |   
| 1 | byte | DetailedDarkmap | 0, 1 |   
| 1 | byte | DetailTexture | 0, 1 |   
| 4 | integer | MaterialIndex | |   
| 1 | byte | isTextured | 0, 1 |  
| **if isTextured > 0 one more vars** | 
| 4 | integer | TextureIndex | | 
| **if (DetailTexture > 0) two more vars** | 
| 4 | integer | DetailTextureIndex | |   
| 4 | integer | Unknown variable   | 1 | 
|** MAP** |  
| 4 | integer | SelfIlluminationMap Index | |   
| 4 | integer | SpecularMap Index | | 
| 4 | integer | BumpMap Index | |   
| 4 | integer | ReflectionMap Index | | 
| 4 | integer | MapCount | | 
|  |
| 4 | integer | Face Count | |
|  | array | Normals1 | | 
|  | array | Face indexes  | |
|  | array | Texture indexes | | 
| 4 | integer | Vertex Count | | 
| 4 | integer | Texture Count | | 
|  | array | Normals2 | |  
| If TextureCount > 0 adding Texture coordinates |
|  | array | Texture coordinates | | 
|  | array | Color map | | 

**Normals1** array is an array, repeated for the *Face Count*. It contains information about normals coordinates. 

##### Table 18. Normals1 array
| Length   | Type    | Description                                        | 
| :------- | :----   | :------------------------------------------------- |
| 4 |      float    | X |
| 4 |      float    | Y |
| 4 |      float    | Z |
| 4 |      float    | Distance from object origin to face, sign defines direction of normal vector |

**Face indexes** array is an array, repeated for the *Face Count*. It contains information about face indexes of a *triangle polygon*. 

##### Table 18. Face indexes array
| Length   | Type    | Description                                        | 
| :------- | :----   | :------------------------------------------------- |
| 2 | integer | First point index |
| 2 | integer | Second point index |
| 2 | integer | Third point index |

**Texture indexes** array is an array, repeated for the *Face Count*. It contains information about texture indexes of a *triangle polygon*.  

##### Table 18. Texture indexes array
| Length   | Type    | Description                                        | 
| :------- | :----   | :------------------------------------------------- | 
| 2 | integer | First point index |
| 2 | integer | Second point index |
| 2 | integer | Third point index |

**???** **Normals2** array is an array, repeated for the *Vertex Count*. It contains information about normals coordinates. 

##### Table 18. Normals2 array
| Length   | Type    | Description                                        | 
| :------- | :----   | :------------------------------------------------- | 
| 4 |      float    | X |
| 4 |      float    | Y |
| 4 |      float    | Z |

**Texture coordinates** array is an array, repeated for the *(Vertex Count)\*(TextureCount)*. It contains information about Texture coordinates. 

##### Table 18. Texture coordinates array
| Length   | Type    | Description                                        | 
| :------- | :----   | :------------------------------------------------- | 
| 4 |      float    | U |
| 4 |      float    | V |

**Color map** array is an array, repeated for the *Vertex Count*. It contains information about faces (without a texture) color map. 

##### Table 18. Color map array
| Length   | Type    | Description                                        | 
| :------- | :----   | :------------------------------------------------- | 
| 4 |      float    | Red |
| 4 |      float    | Green |  
| 4 |      float    | Blue |
| 4 |      float    | Unknown variable |

### EndModel Signature

EndModel signature is 13 bytes long.

| Length | Description                                      |
| :----: | :----------------------------------------------: | 
| 4      | EndModel signature length. Equal to 9.           | 
| 9      | EndModel signature: always equal to 'EndModel'.  | 

### 3. ObjectList section 

##### Table . ObjectList section structure
| №     | Length | Type | Section                  | Description         | 
| :---- | :-- | :-- | :----------------------- | :------------------ |    
| **1** | |    | Header                   |                     |
| **2** | 4 | integer | Root nodes count      | Root nodes count. It is equal 1 always.    |
| **2** |  |  | Root Node Header         | Objects hierarchy   |
| **3** | |     | Nodes array              | Objects hierarchy   | 

##### Table . Header structure
| Length | Type | Description                                         |
| :----: | :-- | :-------------------------------------------------: | 
| 4      | integer | ObjectListList section size.                        | 
| 4      | integer | MN - unknown value.                                 | 
| 4      | integer | "Version." string length. Equal to 8.               | 
| 8      | string | "Version." string.                                  | 
| 4      | integer | Version value.                                      | 
| 4      | integer | "ObjectList." string length. Equal to 11.           | 
| 11     | string | "ObjectList." string.                               |

##### Table . Root node Header structure
| Length | Description                                         |
| :----: | :-------------------------------------------------: | 
| 4      | Section size.                        | 
| 4      | Node type ID                                 | 
| 4      | "Version." string length.               | 
| 8      | "Version." string.                                  | 
| 4      | Version value.                                      | 
| 4      | Root node Name string length.           | 
| 11     | Root node Name string.                               |

##### Table . Nodes array structure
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

##### Table . Node types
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

##### Table . Group node properties
| Length   | Type    | Description                        | Value        |
| :------- | :----   | :--------------------------------- | :----------- |
| 4      | integer | Node Name string length.           | 
|      | string | Node Name string.                               |
|  48    | | Transformation matrix                               |
|  4    | integer | Child nodes Count                                |
|  48    | array | Child Nodes array |

##### Table . Light node properties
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

##### Table . Forest node properties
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

##### Table . Animation node properties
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

##### Table . Particle node properties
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

| Length | Description                                    |
| :----: | :--------------------------------------------: | 
| 4      | EndPOB signature length. Equal to 7.           | 
| 7      | EndPOB signature: always equal to 'EndPOB'.    | 

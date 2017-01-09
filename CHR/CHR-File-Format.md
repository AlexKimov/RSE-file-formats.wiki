# Unofficial CHR File Format description

###### Date: 2017.01 | Version: 0.2a

**Glossary**
    
    GR - Ghost Recon,
    GRE - Ghost Recon engine
    RSB - Red Storm Bitmap

## Table of contents

**1.**  [Introduction](https://github.com/AlexKimov/010Editor-Templates-GR/wiki/CHR-File-Format#overview)

**2.**  [Overview](https://github.com/AlexKimov/010Editor-Templates-GR/wiki/CHR-File-Format#overview)

**3.**  [Sections](https://github.com/AlexKimov/010Editor-Templates-GR/wiki/CHRRSB-File-Format#sections)
     

## Introduction
This document describes the structure of the *CHR file format* used by the **GRE** (Ghost Recon engine). **GR** (Ghost Recon) game **CHR** files are stored in "Model" folder and has an extension of ".CHR". 

## Overview
The **CHR** file contains the information about simple and static in-game 3D objects: guns and equipment, grass, some effects (muzle flash, rain drops) and other. This includes information about materials, textures, 3d geometry, and additional data for a game engine, such as helper points position. The **CHR** files can store only one game object, which will be named as filename in game. You can create **CHR** files with official developer plugin for 3DS MAX 3-5 version. 

##### Notes
> Despite they are similar, there is a difference between **CHR** and CHR game file types. CHR files doesn't support object tagging and animation.

### Overall file structure

The **CHR** file format is divided into two major sections and two signatures as shown in the *CHR file structure*. 

##### Table 1. CHR file structure
| №     | Section                   | Description                        | 
| :---- | :------------------------ | :--------------------------------- |    
| **1** | File Header (signature )  | File header                        | 
| **2** | MaterialList Section      | Materials and textures information |
| **3** | GeometryList Section      | Geometry objects data              | 
| **3** | Points Section            | Geometry objects data              | 
| **4** | EndCHR signature          |                                    |

##### Notes
> The file header has a fixed length; the other three sections are variable in length.

## Sections

### 0. File Header

#### Overview

The CHR header is 15 bytes long.

##### Table 2. File header structure
| Length | Type     | Description                                     | Value         |
| :----- | :--      | :---------------------------------------------- | :------------ |
| 4      | integer  | File signature length. Equal to 11.             | 11            |
| 11     | string   | File signature: always equal to 'BeginModel.'.  | "BeginModel." |

##### Notes
> The file signature is unique file identifier helps game engine to auto-detect the file type on load. Most of GR game files have there unique signatures.  

#### MaterialList section header

MaterialList section header is 41 bytes long.

##### Table 3. MaterialList section structure
| Length | Type    | Description                                        | Value           |
| :----- | :----   | :------------------------------------------------- | :-------------- |
| 4      | integer | MaterialList section size.                         | variable        |
| 4      | integer | Unknown value.                                     |                 | 
| 4      | integer | "Version." string length. Equal to 8.              | 8               |
| 8      | string  | "Version." string.                                 | "Version."      | 
| 4      | integer | Version value.                                     |                 | 
| 4      | integer | "MaterialList." string length. Equal to 11.        | 13              | 
| 13     | string  | "MaterialList." string.                            | "MaterialList." | 

#### 1.1 Materials subsection

##### Table 4. Materials subsection structure
| Length   | Type    | Description                   | 
| :------- | :----   | :---------------------------- | 
| 4        | integer | Object materials count        | 
| variable | array   | Object materials Array        | 

Object Materials Array is a array, repeated for the Object materials count. It is as follows:

##### Table 5. Object materials Array
| Section             | 
| :------------------ | 
| Header              | 
| Material properties | 

##### Table 6. Header
| Length   | Type    | Description                                        | Value           |
| :------- | :----   | :------------------------------------------------- | :-------------- |
| 4        | integer | Section size.                                      |                 |
| 4        | integer | Unknown value.                                     |                 | 
| 4        | integer | "Version." string length. Equal to 8.              | 8               |
| 8        | string  | "Version." string.                                 | "Version."      | 
| 4        | integer | Version value.                                     |                 | 
| 4        | integer | Material Name string length.                       |                 |
| variable | string  | Material Name string.                              |                 | 

##### Table 7. Material properties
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

##### Table 8. Textures subsection structure
| Length   | Type    | Description                | 
| :------- | :----   | :------------------------- | 
| 4        | integer | Object textures count      | 
| variable | array   | Object textures Array List | 

Object textures Array is a array, repeated for the Object textures count. It is as follows:

##### Table 9. Object materials Array
| Size | Section             | 
| :--  | :------------------ | 
|      | Header              |
| 12   | Texture properties  | 

##### Table 10. Header
| Length   | Type    | Description                                        | Value        |
| :------- | :----   | :------------------------------------------------- | :----------- |
| 4        | integer | Section size.                                      |              |
| 4        | integer | Unknown value.                                     |              | 
| 4        | integer | "Version." string length. Equal to 8.              | 8            |
| 8        | string  | "Version." string.                                 | "Version."   | 
| 4        | integer | Version value.                                     |              | 
| 4        | integer | Texture Name string length.                        |              |
| variable | string  | Texture Name string.                               |              | 

##### Table 11. Texture properties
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

##### Table 12. GeometryList section structure
| №     | Section                  | Description                 | 
| :---- | :----------------------- | :-------------------------- |    
| **1** | Header                   |                             |
| **1** | Object Count             |                             |
| **2** | Geometry data array      | Object array                | 

#### GeometryList section header

GeometryList section header is 41 bytes long.

##### Table 13. GeometryList section header
| Length | Type    | Description                                         | Value         |
| :----- | :------ | :-------------------------------------------------- | :------------ |
| 4      | integer | GeometryList section size.                          |               |
| 4      | integer | Unknown value.                                      |               |
| 4      | integer | "Version." string length. Equal to 8.               | 8             |
| 8      | string  | "Version." string.                                  | Version.      |
| 4      | integer | Version value.                                      |               |
| 4      | integer | "GeometryList." string length. Equal to 11.         | 11            |
| 13     | string  | "GeometryList." string.                             | GeometryList. |

Object array is a array, repeated for the Object count. It is as follows:

##### Table 15. Object array
| Length   | Type    | Description                | 
| :------- | :----   | :------------------------- | 
| variable |         | Header                     | 
| 4        | integer | Unknown value              | 
| Object verticies                                | 
| 4        | integer | Vertex Count               |
| variable | array   | Vertex array               |
| Coordinates and indexes                         |
| 4        | integer | Separate mesh Count        | 
| variable | array   | Object geometry data array | 

##### Table 16. Header
| Length   | Type    | Description                                        | Value           |
| :------- | :----   | :------------------------------------------------- | :-------------- |
| 4        | integer | Section size.                                      |                 |
| 4        | integer | Unknown value.                                     |                 | 
| 4        | integer | "Version." string length. Equal to 8.              | 8               |
| 8        | string  | "Version." string.                                 | "Version."      | 
| 4        | integer | Version value.                                     |                 | 
| 4        | integer | Object Name string length.                         |                 |
| variable | string  | Object Name string.                                |                 |

Vertex array is a array, repeated for the Vertex Count. It is as follows:

##### Table 17. Vertex array
| Length | Type   | Description                                        |
| :----- | :----  | :------------------------------------------------- | 
| 4      | float  | X coordinate                                       |
| 4      | float  | Y coordinate                                       |
| 4      | float  | Z coordinate                                       |

 Object geometry data array is a array, repeated for the Separate mesh Count. It is as follows:

##### Table 18. Object geometry data array
| Length   | Type    | Description                                        | Value        |
| :------- | :----   | :------------------------------------------------- | :----------- |


### EndModel Signature

EndModel signature is 13 bytes long.

| Length | Description                                       |
| :----- | :------------------------------------------------ | 
| 4      | EndModel signature length. Equal to 9.            | 
| 9      | EndModel signature: always equal to 'EndModel'.   | 

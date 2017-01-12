# Unofficial POB File Format description

###### Date: 2017.01 | Version: 0.5

**Glossary**
    
    GR - Ghost Recon,
    GRE - Ghost Recon engine
    RSB - Red Storm Bitmap

## Table of contents

**1.**  [Introduction](https://github.com/AlexKimov/010Editor-Templates-GR/wiki/QOB-File-Format#overview)

**2.**  [Overview](https://github.com/AlexKimov/010Editor-Templates-GR/wiki/QOB-File-Format#overview)

**3.**  [Sections](https://github.com/AlexKimov/010Editor-Templates-GR/wiki/QOB-File-Format#sections)

  **3.1** [File Header](https://github.com/AlexKimov/010Editor-Templates-GR/wiki/QOB-File-Format#file-header) 

  **3.2** [MaterialList Section](https://github.com/AlexKimov/010Editor-Templates-GR/wiki/QOB-File-Format#materiallist-section) 

  **3.3** [GeometryList Section](https://github.com/AlexKimov/010Editor-Templates-GR/wiki/QOB-File-Format#geometrylist-section)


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

Object materials Array is a array, repeated for the Objects count. It is as follows:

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

##### Table 19. Object data
| Length   | Type    | Description                                        | Value        |
| :------- | :----   | :------------------------------------------------- | :----------- |
| Object                                                                                 |
| 4        | integer | Vertex Count.                                      |              |
|          | array   | Object Vertex Count.                               |              |
| 4        | integer | Number of separate meshes of the object.           |              |
|          | array   | Meshes Array.                                      |              |
| 4        | integer | Number of separate meshes of the object.           |              |
|          | array   | Meshes Array.                                      |              |
| Tagged points                                                                          |
| 4        | integer | Count.                                             |              |
|          | array   | Array.                                             |              |
| Collision data                                                                         |
| 4        | integer | Count.                                             |              |
|          | array   | Array.                                             |              |
| Tagging information                                                                    |
| 4        | integer | Count.                                             |              |
|          | array   | Array.                                             |              |
| 4        | integer | Count.                                             |              |
|          | array   | Array.                                             |              |

### EndModel Signature

EndModel signature is 13 bytes long.

| Length | Description                                      |
| :----: | :----------------------------------------------: | 
| 4      | EndModel signature length. Equal to 9.           | 
| 9      | EndModel signature: always equal to 'EndModel'.  | 

### 3. ObjectList section 

| Length | Description                                         |
| :----: | :-------------------------------------------------: | 
| 4      | ObjectListList section size.                        | 
| 4      | MN - unknown value.                                 | 
| 4      | "Version." string length. Equal to 8.               | 
| 8      | "Version." string.                                  | 
| 4      | Version value.                                      | 
| 4      | "ObjectList." string length. Equal to 11.           | 
| 11     | "ObjectList." string.                               |

### EndPOB Signature

EndPOB signature is 39 bytes long.

| Length | Description                                    |
| :----: | :--------------------------------------------: | 
| 4      | EndPOB signature length. Equal to 7.           | 
| 7      | EndPOB signature: always equal to 'EndPOB'.    | 

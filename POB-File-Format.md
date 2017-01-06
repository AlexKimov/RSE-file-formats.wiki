## Introduction
This document describes the structure of the POB file format used by the **GRE** (Ghost Recon engine). **GR** (Ghost Recon) game **POB** files are stored in "Model" folder and has an extension of ".pob". 

## Overview
The **POB** file contains the information about static, dynamic (animated) and moving in-game 3D objects: vehicles, aviation, military equipment, effect particles. For example, tanks or helicopters, guns, boats and explosion effects are stored in this type of game files. **POB** includes information about materials, textures, 3d geometry, and additional data for a game engine, such as object tagging. **POB** file can store only one tagged in-game object, i.e. one tank T82 or one machinegun. You can create **POB** files with official developer plugin for 3DS MAX 3-5 version. 

##### Notes
> Despite they are similar, there is a difference between **POB** and QOB game file types. The main one is that QOB files doesn't support object animation.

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
| **1** | Header Section           |                     |
| **2** | MaterialList subsection  | Object materials    | 
| **3** | GeometryList subsection  | Object textures     | 

#### MaterialList section header

MaterialList section header is 41 bytes long.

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

MaterialList section header is 41 bytes long.

| Length | Type    | Description                                        | Value           |
| :----- | :----   | :------------------------------------------------- | :-------------- |
| 4      | integer | MaterialList section size.                         | variable        |
| 4      | integer | mn - unknown value.                                | variable        | 
| 4      | integer | "Version." string length. Equal to 8.              | 8               |
| 8      | string  | "Version." string.                                 | "Version."      | 
| 4      | integer | Version value.                                     | variable        | 
| 4      | integer | "MaterialList." string length. Equal to 11.        | 13              | 
| 13     | string  | "MaterialList." string.                            | "MaterialList." | 


### 2. GeometryList section 

#### GeometryList section header

GeometryList section header is 41 bytes long.

| Length | Description                                         |
| :----: | :-------------------------------------------------: | 
| 4      | GeometryList section size.                          | 
| 4      | MN - unknown value.                                 | 
| 4      | "Version." string length. Equal to 8.               | 
| 8      | "Version." string.                                  | 
| 4      | Version value.                                      | 
| 4      | "GeometryList." string length. Equal to 11.         | 
| 11     | "GeometryList." string.                             | 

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

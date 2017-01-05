## Introduction
This document describes the structure of the POB file format used by the GRE (Ghost Recon engine).

## Overview
The POB file contains the information about static or dynamic 3D objects. This includes information about materials, textures, 3d geometry and additional data for a game engine.

### Overall file structure

The POB file format is divided into four major parts, as shown in the POB file structure. 

| Section                 |
| :---------------------: |  
| 0. File Header Section  |
| BeginModel Signature    | 
| 1. MaterialList Section |
| 2. GeometryList Section | 
| EndModel Signature      |
| 3. ObjectList Section   |
| EndPOB signature        |

1. File header (File Header Section).
1. Materials and textures information (MaterialList Section).
1. Geometry objects data (GeometryList Section).
1. Objects (node) hierarchy (ObjectList Section).

##### Notes
The file header has a fixed length; the other four sections are variable in length.

## Sections

### 0. File Header Section

The file header contains the basic file properties. The POB header is 21 bytes long.

| Length | Description                                 |
| :----: | :-----------------------------------------: | 
| 4      | File signature length. Equal to 9.          | 
| 9      | File signature: always equal to 'BeginPOB'. | 
| 4      | File creation date.                         |
| 4      | File modified date.                         | 

### BeginModel Signature

BeginModel signature is 15 bytes long.

| Length | Description                                         |
| :----: | :-------------------------------------------------: | 
| 4      | BeginModel signature length. Equal to 11.           | 
| 11     | BeginModel signature: always equal to 'BeginModel'. | 

### 1. MaterialList section 
<a name="overview"/>
#### MaterialList section header

MaterialList section header is 41 bytes long.

| Length | Description                                         |
| :----: | :-------------------------------------------------: | 
| 4      | MaterialList section size.                          | 
| 4      | MN - unknown value.                                 | 
| 4      | "Version." string length. Equal to 8.               | 
| 8      | "Version." string.                                  | 
| 4      | Version value.                                      | 
| 4      | "MaterialList." string length. Equal to 11.         | 
| 11     | "MaterialList." string.                             | 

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

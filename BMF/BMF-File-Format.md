# Unofficial BMF File Format description

###### Date: 2017.01 | Version: 0.6

**Glossary**
    
    GR - Ghost Recon,
    GRE - Ghost Recon engine
    RSB - Red Storm Bitmap

## Table of contents

**1.**  [Introduction](https://github.com/AlexKimov/010Editor-Templates-GR/wiki/BMF-File-Format#overview)

**2.**  [Overview](https://github.com/AlexKimov/010Editor-Templates-GR/wiki/BMF-File-Format#overview)

**3.**  [Sections](https://github.com/AlexKimov/010Editor-Templates-GR/wiki/BMF-File-Format#file-structure)

## Introduction
This document describes the structure of the BMF file format used by the **GRE**. The **GR** game **BMF** files are stored in "Motion" folder of the original game and have an extension of ".bmf". 

## Overview
The **BMF** is character animation data file used to store bones animation data. You can create the **BMF** files with an official developer plugin for 3ds Max. 

### File structure

#### Table 1. BMF file structure
| Length | Type     | Description                                  | Value       |
| :----- | :--      | :------------------------------------------- | :---------- |
| 4      | float  | Unknown variable           |            |
| 4      | integer  | Keys count          |            |
| 4      | integer  | Bones Count          | 21 - chr standard bones count          |
|       | array  | Bones animation data array          |          |

#### Table 2. Bones animation data array
| Length | Type     | Description                                  | Value       |
| :----- | :--      | :------------------------------------------- | :---------- |
| 4      | integer  | Name string Length           |            |
| 4      | string  | Name string         |            |
| 4      | integer  | Position keys Count          |            |
| **Bone position keys array** |
| 4      | float  | X         |            |
| 4      | float  | Y         |            |
| 4      | float  | Z        |            |
| 4      | integer  | Rotation keys Count           |            |
| **Bone rotation keys array** |
| 4      | float  | X         |            |
| 4      | float  | Y         |            |
| 4      | float  | Z        |            |
| 4      | float  | Angle        |            |

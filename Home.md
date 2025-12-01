# Welcome to the JHL-digipres-manual wiki!
This wiki provides workflow and instructions for the John Hay Library's born-digital and removable media processing workflows. 

## Overview of born-digital life-cycle 
This manual breaks down workflows into 4 major sections.  

### [Acquisition Pre-Ingest](https://github.com/h3wwang/JHL-digipres-manual/wiki/Acquisition-and-Pre%E2%80%90Ingest)
* Gift or Purchase Airtable 
* Born-digital questionnaire 
### [Transferring files to Hay](https://github.com/h3wwang/JHL-digipres-manual/wiki/Transfer)
* How to transfer files based on location and carrier type
* Site Visits
### Accessioning and Processing 
* Workflows for running reports
* ArchivesSpace Accessioning (maybe with lives with cataloging)

#### Cataloging
* ArchivesSpace
  * Arrange, describe, digital archival objects (DAO)
* RIAMCO
* Alma
  * Holding type

### Preservation Storage & Access
Packaging for preservation based on access type
* local Preservation Server
* Brown Digital Repository
* Public Collections on Google Drive
* Physical media storage


***


## Tool Registry 
In-house tools we use to transfer, accession, and process born-digital materials

### Hardware we have in-house:
| Hardware | Usage |
| ------- | ------ |
| Primary list of hardware used when transferring born-digital files | When do we use this? |
|Cassett Player||
|External DVD/CD Drive|Read optical discs|
|External Hard drives|Variety of 1-4TB external drives for transferring material|
|macBook Pro|macOS procesing station|
|Writeblocker|Safely read external drives|
|VHS Player||
|PRock Windows Desktop|Processing station| 
|ZebraPrinter|Printer in the Bindery to print labesl for removable media|


### Software we use in-house: 
Note: Software is prone to updates and modifications that may not be updated in the instructions yet. Please notify the Digital Archivist if an instruction is out of date. 

| Software | Type | Usage | Instructions |
| ------- | ------ | --|---|
| Software we use for accessioning and processing born-digital files | Browser; commandline; system type | When do we use this? | Links|
|Airtable| Browser |Tracking acquisition information and initial information gathering||
|ArchivesSpace| Browser |Primary collection record containing inventory and Digital Archival Object links to where the files are stored on the Preservation server and publicly |https://brownstaff.as.atlas-sys.com/|
|Audacity|GUI|Application to reformat VHS, MiniDV, Cassettes||
|bagit|commandline|Script to package files for preservation storage (AIP)||
|bash|Commandline for macOS|Script to run simple command transformations||
|Bulk Extractor|Commanline for macOS|Brunnhilde dependencey to ID Personal Identifying Information||
|Brunnhilde|Commandline for macOS| Scripts package to generate reports on files and directories. PII, duplicates, dates, viruses |[Instructions](https://github.com/h3wwang/JHL-digipres-manual/wiki/Brunnhilde-Instructions/_edit#instructions) |
|ClamAV|Commandline|Script to virus scan files and directories. Can only scan up to 2 GB!!||
|DROID|GUI for Windows|Reports for file format identification||
|Homebrew|Commandline for macOS|Downloading packages|
|FFmpeg|Commandline|Scripts to manipulate audiovisual files, such as conversion||
|MediaInfo|GUI for Windows, commandline for macOS|Metadata reports for audiovisual files||
|Mailbagit|Commandline|Script to convert and package mail containers (MBOX, PTS, etc)||
|PhotoRec|Commandline for macOS|Recover delted items||
|Python|Commandline|Scripts to batch run processes such as converting files, finding files or paths, etc |
|Rclone|Commandline| Downloading, uploading batch files to cloud storage (Google Drive, Dropbox, etc) ||
|Renamer(lite)|GUI for Windows|Batch file renaming||
|Robocopy|Commandline for Windows|Built in utility to transfer files locally||
|rsync|Commandline for macOS| Transferring files locally or to the server||
|Sigfried|Commandline & Browser|Brunnhilde dependency to ID file formats. Browser, you can drag and drop a file|https://www.itforarchivists.com/siegfried|
|Starfish|Browser|Server maintenance platform used by OIT (only used by Digital Archivist)||
|Sublime|GUI|Text editor to write scripts||
|TerraCopy|GUI for Windows|Transferring files locally or to the server||
|Tree|Commandline|Directory listing||
|XnConvert|GUI|Batch converting image file||
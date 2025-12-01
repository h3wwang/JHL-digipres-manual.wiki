# Carrier Type Overview
How we transfer materials to the John Hay will depend on the native file format type. This section outlines steps for each type. 

## Removable Media 
As of 2024 JHL does not reformat legacy media in-house. Our goal is to package media for a vendor to reformat. 

**See [INSTRUCTIONS] to prepare legacy media to be sent to a vendor.**

* There are special cases where we can reformat in-house:
  * One-off cassette tapes and VHS tapes at JHL
  * Certain types of audio carriers at the Orwig Music Library
  * Brown's Media Service (this should only be utilized for University Archives materials.) 

Glossary of removable media and terms that have been used in the past:

| Umbrella Term | Instance of Language Used | Reformat Type |
| ---| ---| ---|
|Audio cassette|Audio tape, regular cassette, audio recording, sound recording|vendor|
|VHS|Video cassette tape, video tape, video, video recording, magnetic tape|vendor|
|Reel-to-Reel|Reel, reel-to-reel magnetic tape,reel-to-reel tape|vendor|
|MiniDV tape|MiniDV video cassette tape, CES miniDV's|vendor|
|Vinyl|Phonograph, Edison disc record|vendor|
|Floppy disk|Computer disk, 3.5" floppy disk|vendor|
|Zip disk|disk|vendor|
|Optical Disk|CD, compact disk, CD disks, DVD|inhouse|
|External hard drive||inhouse|
|Thumb drive|Thumb, drive|inhouse|

***

## Born-Digital 
_Note that platforms may change over time and will need to be updated_

| Carrier Type | Step-by-step Instructions |
| ----| ---- |
| Computer files, laptop files,| |
| DropBox | |
| Google Drive |[Step by Step Google Drive download or upload](https://github.com/h3wwang/JHL-digipres-manual/wiki/Google-Drive)|
| Gmail |[Step by Step Gmail Export Instructions](https://github.com/h3wwang/JHL-digipres-manual/wiki/Gmail)| 
|iCloud| |
|Apple Mail| [Step by Step Apple Mail Export Instructions](https://github.com/h3wwang/JHL-digipres-manual/wiki/Mac-OS-Applications#apple-mail)|
|iMessages|[Step by Step iMessages Extraction Instructions](https://github.com/h3wwang/JHL-digipres-manual/wiki/Mac-OS-Applications#imessages)|
|Apple Photos App| [Step by Step Photos Extraction Instructions](https://github.com/h3wwang/JHL-digipres-manual/wiki/Mac-OS-Applications#photos-library) |
|LinkedIn | [Step by Step LinkedIn Data Download Instructions](https://github.com/h3wwang/JHL-digipres-manual/wiki/LinkedIn) |
| Facebook |[Step by Step Facebook Data Download Instructions](https://github.com/h3wwang/JHL-digipres-manual/wiki/Facebook) |
| Websites | | 

## 'Remote' File Transfers
_Note: Many online platforms now require two-factor authentication to access an email account, social media account etc. If the donor is living it is best to walk through the process of exporting their data together. If the donor is deceased, you will need to work with the family member or friend who has access to the account to determine where the two-factor authentication goes to and coordinate access._ 


## On-Site Acquisition File Transfers
If a Digital Preservation staff is joining a curator for an acquisition trip, it is important to fill out the [Born Digital Supplemental Airtable Form](https://airtable.com/appJy00zXlWyvaVRu/shrj85EekwVDRkEO3) prior to the visit. 
This helps inform: 

* Collect contextual information regarding what donors know about their born-digital material and assess where more information is needed to proceed
* Appraise born-digital formats and content
* Make plans regarding the technical feasibility of transfer depending on carrier types
* Make recommendations regarding the method of transfer such as on-location or external hard drive transfers.
* Use tools like write-blockers when necessary to protect files during appraisal and transfer.

If a digital preservation staff cannot join the trip, schedule a Zoom call to walk through the depositor on selection and transfer via an external hard drive to mail to the John Hay. 

Transfer workflow from a depositor's computer or hard drives [LINK TO STEP By STEP?] 
1. Check-list of hardware to pack [Important to know what operating system the depositor is working on]
2. Create a Google Drive Share folder with the depositor prior to site-visit 
3. Create a copy of the transfer tracking template spreadsheet and save it to the destination folder in the shared drive created above 
* Once the files have been transferred the transfer tracking spreadsheet should be moved to the relevant JHL-Collection Files share drive

**Considerations:**
* Volume of born-digital material
* Transfer time
* Uniqueness of files
* Active use of equipment

## Institutional Born-Digital Transfers
Records should be transferred via Google Drive to the **University Archives Records Transfer Inventories** shared Google Drive. 
1. Jennifer Betts, University Archivist, creates a dedicated share folder for the transferring department in the University Archives Records Transfer Inventories shared drive 
1. Initial departmental transfers are also tracked in the [University Archives Departmental Transfer Airtable Form](https://airtable.com/apppIaqMQ7UD3GjIs/tblDHCBzry4w7L6L2/viw9HlkUL2gd2MAMF?blocks=hide)- filled out by departments
2. Jennifer Betts creates a copy of the [Brown Records Transfer_Template ](https://docs.google.com/spreadsheets/d/1p5q5Crbmf76XFmAzS-wYXqZNB1Fpf-LvUNZBJmdJSrg/edit#gid=0) for the department.
  * There is a tab for analog material inventory
  * There is a tab for born-digital material inventory
4. University Archivist has communicated with the depositor how to manage the folder structure. 
1. Digital Archivists uses RCLONE to transfers the records from Google Drive to a local station for processing
1. Transfer to the `Digital Preservation server/University Archives` folder for long-term storage
1. Creates Accession in ArchivesSpace with Digital Object linking to `Preservation Server`
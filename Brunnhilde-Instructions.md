## Usage
Brunnhilde is a macOS or Bitcurator functioning script that generates aggregate reports of files in a directory or disk image based on input from Richard Lehane's [Siegfried](http://www.itforarchivists.com/siegfried).
It utilizes clamscan for virus scanning, bulk_extractor for PII scanning, Tree to create a directory listing, and generates reports in html and csv. 

## How to install
Github Repo: https://github.com/tw4l/brunnhilde 
Blog post: https://www.dpconline.org/blog/blog-niamh-murphy-brunnhilde-installation 

**Dependencies:**
* ClamAV
* Tree 
* Bulk_extractor
* Sleuthkit 

Check if Brunnhilde is downloaded
`Brunnhilde.py -- version` 

If not then try either downloading with the following command, note the difference in pip vs pip3 depending on what Python you use. 

`sudo pip install brunnhilde`
or
`sudo pip3 install brunnhilde`


***

# Instructions
Before running brunnhilde first: 

Check what version
`Brunnhilde.py --version` 
* if nothing appears in terminal, follow the instructions to [install](https://github.com/h3wwang/JHL-digipres-manual/wiki/_new#how-to-install)

Update clamscan 
`freshclam`

## Syntax 
`brunnhilde.py [parameters] [file path to scan] [directory/to/create/Output]`

* The parameters will tell brunnhilde which dependencies to run or not to run
* The directory for reports must be called ‘Output’

**Some Parameters**

|Parameters|Description|
|---|---|
|||
|||
|||
|||


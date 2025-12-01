## Usage
Brunnhilde is a macOS or Bitcurator functioning script that generates aggregate reports of files in a directory or disk image based on input from Richard Lehane's [Siegfried](http://www.itforarchivists.com/siegfried).
It utilizes clamscan for virus scanning, bulk_extractor for PII scanning, Tree to create a directory listing, and generates reports in html and csv. 

### When to Use

* Run post transfer to JHL to generate reports that will inform processing decisions and arrangement needs. 
* Review for duplicate files, problematic files etc

_Note: We typically run clamAV post-transfer as a first safety precaution. Thus, we don't always virus scan again at this stage to save on processing time._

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
`brunnhilde.py --version` 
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
|`brunnhilde.py --version`|Check what version you have installed|
|`[“file path to scan”]`|Specifies the directory for which you want to scan files. <br> **Always enclose in double “quotes”**|
|`[output directory to create]`|File path and name of the directory to create. `user/Desktop/Output` → means create an Output folder on the Desktop for the reports <br>**Always enclose in double “quotes”**|
|`-b, --bulkextractor`|Run bulk_extractor|
|`-n , --noclam`|Disable virus scanning if this was conducted separately|
|`-ndz`|Scan a diskimage: <br> - scan a disk image (-d), skip the clamav virus check (-n), and instruct Siegfried to scan the contents of zip, tar, gzip, warc, and arc archive files (-z)|
|`-l, --largefiles`|Enable scanning of maximum size file|
|`-o, --overwrite`| Overwrite output directory that already exsists|
|`--hash [HASH_Type]`|Brunnhilde uses the md5 hash algorithm by default. Other options are sha1, sha256, sha512, or none. Hash’s are helpful for information about duplicate files in the source|

#### Example

`processingstation~ % brunnhilde.py -bndz "/Users/processingstation/Desktop/Screenshots" "/Users/processingstation/Desktop/Output"`

[INSERT IMAGE]

Results are generated and saved to the `Output` folder.  

### How Reports are Created

1. Clamscan Virus scan will run first. When the scan is complete you’ll get a Scan Summary.
[IMAGE]

2. Siegfried runs second. Siegfried will list out error file verifications within terminal. You can then review these in the `siegfried.csv` report. 
[IMAGE]
   * **Different types of Warnings**
   * Siegfried utilizes PRONOM’s file format registry to verify file extensions. Verification happens at two stages at the container level/extension listed in the file name & within the signature (file format information within the byte-sequence) 

|Warning Message|Meaning|
|---|---|
|Match on extension| Extension-based identification merely maps a file format extension, e.g. ‘.docx’, ‘.doc’, ‘.csv’, to a list of “known” extensions and their **file format name.**|
|no match; possibilities based on extension are fmt/412, fmt/473, fmt/494|Possible extensions|
|extension mismatch|An “extension mismatch” will be returned when a Signature or Container identification is returned but the mapped extension is considered to be incorrect. A file named myfile.doc is ID’ed as a spreadsheet.|
|No match|Unable to identify file from container or signature against registry|
|Empty source|When Siegfried encounters 0 bytes to scan. If you know there should be files in this location, there may be an issue with transfer; otherwise, it may also be an empty folder |

3. BulkExtractor runs last

***

### What do these outputs mean?
These reports should be moved to the network server with the Bagged data. 

**Bulk_extractor:** this folder houses a bunch of .txt file reports of the various scans bulk_extractor runs. The most important files to review are the pii.txt & report.txt. If you want to see which files include information such as phone numbers, email addresses, navigate to the relevant .txt files for a file listing. If the report doesn’t return any pii we could delete this folder.


**csv_reports:** this folder houses around 8 .txt files with information about file version, duplicates, errors, unidentified, etc (all of these are in separate .csv files but are unified in the siegfried.csv) *Note that siegfried will 
* Errors files 
  * Word files: Try to open with Microsoft Word to restore old word files if this works, replace the corrupt file and save as the new file format.
If not, try to open the file in a text editor and copy out legible text into a new .txt file. Export it as a PDF and save it with the same file name and location.
If neither method works test the file against Siegfried’s online version (https://www.itforarchivists.com/siegfried/) if the online version validates the file then leave the file as is. If there is still an issue with opening the file talk to the supervisor. 
* Unidentified files
  * Scan the unidentified report file to see if there are any formats you don’t recognize or are outside our preservation recommendations. Otherwise, ignore listing 

* Duplicate files
  * Reviewed the .csv file and noted major top level folder duplicates. I.e. folder level duplication. In many cases if there are duplicate files in various places throughout the directory structure keep those files as is. Contextually we are preserving how files were associated and used. For example if a headshot was used multiple times for various promotion or grants we want to keep the material together. 

**Logs:** this folder houses the clamscan virus check report and the bulk_extractor report (this does not include files bulk_extract flags, just what bulk_extractor did)

**Report.html:** This is an html report that contains all the information in a human readable report derived from the scan, including flagged files by bulk_extractor. This should be moved to the Bag top level folder. 

**Siegfried.csv:** combined file of all the files in the csv_report folder. File version, size, modification date, HASH, version, mime information.  This should be moved to the Bag top level folder. 

**Tree.txt:** directory listing of the scanned directory 


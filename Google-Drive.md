# Downloading files from Google Drive

## rclone 

When downloading large batches of files from Google Drive, use `rclone` a command-line base tool 

### Installing rclone (ADD LINK) 

* You will need to install rclone on the computer you download the files to locally. 

## Using rclone 

### New configuration 

How to add a new rclone connection to a specific Google Drive folder also called a remote.
[rclone documentation](https://rclone.org/drive/)

1. Open **Terminal**
2. Type `rclone` hit enter to ensure rclone is installed correctly 
3. `rclone config` will return a list of options:
```
Current remotes:
Name                 Type
====                 ====
gdrive_ds            drive

e) Edit existing remote
n) New remote
d) Delete remote
r) Rename remote
c) Copy remote
s) Set configuration password
q) Quit config
e/n/d/r/c/s/q> n

```

4. Select `n` for a new remote connection 
5. Name the remote connection 
6. Specify the storage type ## for `Google Drive` from the provided list using the number associated with it.
7. Default settings
```
Storage> drive
Google Application Client Id - leave blank normally.
client_id>
Google Application Client Secret - leave blank normally.
client_secret>
```
8. Now you need to scope access permission to the Google Drive: We typically use `1 or 2`
* 1 is for full access 
* 2 is read-only with download permissions (Use this for incoming transfers)

``` 
Choose a number from below, or type in your own value
 1 / Full access all files, excluding Application Data Folder.
   \ "drive"
 2 / Read-only access to file metadata and file contents.
   \ "drive.readonly"
   / Access to files created by rclone only.
 3 | These are visible in the drive website.
   | File authorization is revoked when the user deauthorizes the app.
   \ "drive.file"
   / Allows read and write access to the Application Data folder.
 4 | This is not visible in the drive website.
   \ "drive.appfolder"
   / Allows read-only access to file metadata but
 5 | does not allow any access to read or download file content.
   \ "drive.metadata.readonly"

```
9. Service Account Credentials JSON file path - leave blank (default)
10. Edit advance config - leave blank (default):

11. Use web browser to automatically authenticate rclone with remote? - `Y`

```
 * Say Y if the machine running rclone has a web browser you can use
 * Say N if running rclone on a (remote) machine without web browser access
If not sure try Y. If Y failed, try N.
y) Yes
n) No
y/n> y
```

12. If your browser doesn't open automatically, go to the following link: http://127.0.0.1:53682/auth
Log in and authorize rclone for access via Gmail.

13. Configure this as a Shared Drive (Team Drive)?
* `Yes` only if the Gdrive is a shared drive
* `No` if Google Folder in your drive ([for shared with you Google Folders](https://github.com/h3wwang/JHL-digipres-manual/wiki/Google-Drive/_edit#accessing-shared-with-me-google-folders))
```
y) Yes
n) No
y/n> n
```
14. Keep this “[NAMED_Remote]” remote? → leave blank (default) > enter
15. Quit the config → q > enter

### Accessing ‘Shared with Me’ Google folders

1. Create new remote config follow steps 1-12 in the New Configuration section above.
2. At step 13 → Configure this as a Shared Drive? N > enter
3. By selecting N, you are creating a remote to your main **Drive folder**
4. Keep this “[gdrive_name]” remote? → leave blank (default) > enter
5. Quit the config → q > enter

You have now created a new remote to your Google Drive.

6. Test if rclone can access ‘shared with me’ folders and files 
7. `rclone --drive-shared-with-me lsd [name_of_remote]:` 
8. Terminal should print all the shared folders and files 

To access the files in a specific shared with you folder you will continue to use the flag but add the file path to your remote name

`rclone --drive-shared-with-me lsd “[name of remote]:foldername”`

9. You can now use different rclone commands to pull metadata or copy the files 
10. To print size (defaults to recursive) of a directory and number of files: 
` rclone --drive-shared-with-me size “[name of remote]:foldername”`

**Note: Due to Google drive specifications, some files sizes are not readable, rclone with print the number of files read as zero bytes.**

***

## Download with rclone: 
1. From terminal
 `rclone copy "[remote_name:folder/path/in/googledrive]""[local/file/path/to/destination]"`

## Upload with rclone:
1. From terminal `cd` into the directory with the files to upload 
2. type `rclone` > enter
3. `rclone copy "[local/file/path]" "[remote_name:path/to/folder]"

Example 

```
rclone copy “Zoom” “gdrive_pembroke:Donnor_name/Zoom_files”

```
***

## Quirks to beware of

### Duplicate file names:
* Google Drive allows duplicate file names within the same folder 
* Rclone will skip these upon download 
* It will print the file path to the skipped item, but then we’d have to manually go copy those files 

* Downloading from Google into a zip (the system renames the duplicate file with a (#)) will alter the created and modification date to the date of the download or a completely incorrect date.

#### Solution

Provided by Shelly Black [Github](https://github.com/ShellyYBlack/rclone_copy_rename/tree/main)
Bash script that incorporates the `lsf` and `copyid` commands
* rclone [dedupe](https://rclone.org/commands/rclone_dedupe/) to rename all duplicates at the source. Perhaps that's not ideal for the original copy of the files. 
* Get a list of the files that are duplicates/skipped and then copy them later using the -[-copyid](https://rclone.org/drive/#copyid) option and have the output name be a different filename? 
* You could find the file IDs using the [lsf](https://rclone.org/commands/rclone_lsf/) command ("--format pi" to list the path and ID).

```
#!/bin/bash

# List all files and IDs, and save as TXT
rclone lsf -R --files-only --format pi GDrive:Born\ Digital/Born\ Digital\ Initiative\ 1.0/Electronic\ File\ Transfers/Shelly_Test > $HOME/Desktop/path_ID_list.txt
# For numbering logic to work, duplicate names need to be grouped together
sort -n -o $HOME/Desktop/path_ID_list.txt $HOME/Desktop/path_ID_list.txt 

while IFS=';' read -r path ID
do
    if ! [ -f $HOME/Desktop/rclone/"$path" ]; then
        rclone backend copyid -Pv --log-file $HOME/Desktop/log.txt GDrive: $ID $HOME/Desktop/rclone/"$path"
        i=1
    elif [ -f $HOME/Desktop/rclone/"$path" ]; then
        rclone backend copyid -Pv --log-file $HOME/Desktop/log.txt GDrive: $ID $HOME/Desktop/rclone/"${path%.*}"_copy""$i""."${path##*.}"
    fi
    (( ++i ))
done < $HOME/Desktop/path_ID_list.txt
```

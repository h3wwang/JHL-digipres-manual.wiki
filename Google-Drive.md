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
* `No` if Google folder is just shared with you
```
y) Yes
n) No
y/n> n
```
14. Keep this “[NAMED_Remote]” remote? → leave blank (default) > enter
15. Quite the config → q > enter

### Download with rclone 



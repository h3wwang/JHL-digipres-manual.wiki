# Transferring from Mac OS Applications

This page outlines how to access and transfer files from Apple applications. 

## Apple Mail
* Our preferred file format for exporting emails from Apple Mail is `.MBOX` files 
* It is best to organize the email threads into folders before export. This should be a conversation between the curator, depositor, and the Digital Archivist prior to transfer.

**WE HIGHLY advise against exporting a whole Inbox.**

### Export and Transfer workflow
1. In the Mail app on the depositor's Mac, [select one or more ](https://support.apple.com/guide/mail/aside/glos3b057c3a/16.0/mac/14.0)folders, then right-click over the selected folders and select Mailbox > Export Mailbox.
<details>

<summary>Tips for selecting items</summary>

* Select an item: Move the pointer over the item, then click it.

* Select multiple items: Press and hold the Command key, then click the items.

* Select multiple items that are next to each other: Click the first item you want to select, press and hold the Shift key, then click the last item.
</details>

2. Choose a folder destination on your local computer, then click **Choose**.
* Mail exports the mailboxes as .mbox packages. If you previously exported a mailbox, Mail doesn’t overwrite the existing .mbox file; it creates a new .mbox file, such as My_Mailbox_3.mbox.
3. The .mobx file has now downloaded to the local computer
1. Coordinate with the depositor to share the .mbox (Google Drive, Dropbox, etc)  
1. Create a new folder in Apple Mail to transfer future files to Brown University so we avoid duplicate emails.

See processing email section for processing emails. [ADD LINK]

## iMessages
* iMessages are stored in `.ichat` files that are proprietary to Apple and not human-readable. 
* Precursor iMessage files were `.chat` files that you could view in a text editor. 
* Accessing iMessages will depend on whether the depositor has their iPhone and Mac computer synced or not. 
  - If the iPhone **is backed up** on the Mac you can access the iMessage Library and create a backup 
  - If the iPhone **is not backed up** on the Mac you will need to use **iMazing**

### iMessages synced to the Message App on Mac computer

**BETA**
For depositor running Big Sur OS onwards the Message App library is saved in a chat.db (database file) in `~Library/Messages`. This is not human-readable and will need to be extracted. 
1. Export a copy of the chat.db
1. Use OpenSource [imessage-exporter from GitHub](https://github.com/ReagentX/imessage-exporter) to run on the chat.db database to export to .txt files. 
   - Additional [Documentation] (https://docs.rs/imessage-database/latest/imessage_database/index.html) 

**DEPRECATED**:
**UPDATE**: The Archive folder is no longer created from Big Sur onwards. The Messages app are now saved in chat.db file in Library/Messages is not human-readable. 

1. If the donor has their iMessages synced to the Messages app on their Mac
computer you should be able to locate the Messages Archives at `~/Library/Messages`.
1. There you will find an Archive folder and hopefully .ichat files. The
catch, you'll have to sift through to find the threads you want to pull.
1. Once you've located the .ichat files you can use this repo (
https://github.com/Amethyst-Software/convert-ichat-files) to convert the
.ichat files to .rtf or .txt. 
   - Note the code is built for macOS,
additionally, you'll lose attachments in the conversion, which
leaves the added fun of having to sift through the Attachments folder in 
`~/Library/Messages`.



### Export and Transfer workflow


## Photos Library
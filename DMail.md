# About
The DMail program offers a user interface to send simple messages with file attachments between devices. It does so by sending files via the [[FTP|ftp]] program to a central server. The recipient's device then fetches these files and they are deleted from the server. In an unmodified environment, each device only fetches messages that are addressed to it. The address is the computers ID.

To open DMail, simply run the `dmail` command. There are no arguments.

# First steps
## Setting up a server
Servers for DMail should be in permanently loaded chunks, like the spawn chunks, to insure that messages can always be sent to and fetched from this server. You can find your spawn chunks using a compass.

DMail servers are dedicated [FTP](ftp) servers. Place your computer, then [install ts](s#setting-up) on it and run `ts install ftp`.
Next, you want to add a startup file that is run **after** the ts startup. We will use the file startup/xhost.lua for this tutorial. Edit the file by running `edit /startup/xhost.lua` and type the following commands in it:
```lua
shell.run("ts", "update")
shell.run("ts", "install", "ftp")
shell.run("ftp", "host", "dmail", "rw")
```
This will:
- update ts
- update ftp
- start the ftp host in the directory dmail/ with read and write permissions.

Restart the computer. The console will tell you what the server ID is. You can then add this ID to you list of lookup servers or set it as your main server.

## Setting up DMail
If you haven't already, install DMail by running `ts install dmail`.\
When launching DMail for the first time, you will see the config screen. Here, you have to enter a main server ID. This is the server your messages will be sent to.

## The new message notification
You might want to get notifications if you have unread messages. DMail doesn't offer a directly accessible solution for this, but ships with a script that can be run at startup. To get notifications for new messages when you start the device, edit any startup file (i.e. startup.lua) and add the following code:
```lua
shell.run("/programs/dmail/unread_notification.lua")
```

# The UI
The DMail program runs entirely on UI. To navigate the UI, use the arrow keys and press enter to click a button. In advanced computers, you can also navigate the UI using your mouse. In number fields, you can type digits to change the number, press backspace to delete the last digit or press delete to set the number to zero, or if it's a list to delete the element.

## The Main Menu
This menu shows a list of buttons that take you to other menus. Pressing Exit terminates the program.

## Inbox
This menu shows you a list of messages you have received. Every time you open this menu, messages from all lookup servers are fetched.
In this menu you can open or delete messages or navigate to the new message screen.

On the top of the screen you will see how many unread messages you have. Underneath are three buttons:\
**all**/**none**: select all messages or deselect all messages.\
**read**: select all read messages and deselect all unread ones.\
**delete**: delete all selected messages.

Underneath you will potential errors that occurred during loading. As of version 1.0, you may receive an error if a lookup server has never had a message for you.

Next up is the message list. Here you can see all messages fetched from any lookup server or stored on your device. Unread messages will be displayed white, read ones will be displayed gray. Clock on the circle on the left to select or deselect a message, or on the message sender or subject to open the message. If you use keyboard navigation, the currently selected element will be drawn orange.

Finally, at the very bottom of your screen will be the Menu button which takes you to the main menu and the new message button which takes you to the new message screen.

## New Message
In this screen you can write messages to other people.

At the very top you will see three buttons:\
**Back**: this button will take you to the Inbox or close the attachment list. If you have a message written, you will be asked to confirm if you really want to go back to the inbox.\
**Attachments**: this button will show the attachment list.\
**Send**: this button will try to send the message to the configured main server. A popup will tell you whether the message was successfully sent and if any attachments couldn't be sent.

Next up are text fields for the subject (Sub:) and recipient (To:). The subject line should be short. In the recipient line you can either type the ID of the recipients device or a contact name if you have them in your contact list. The typed string will be green if it is a positive integer or a valid contact name.

Finally, you will either see the message body or the attachment list. In the message body, you can type anything you want to tell the recipient. At the bottom of the body will be a list of your attachments that contains only the file names. These attachments will always be green.\
In the attachment list, you can write paths to files that should be sent with your message. If a specified file was not found, the path will be red. If it was found, it will be green. For readability, all paths that are not currently being edited are cropped to just the file name.

## Contacts
In this screen you can manage your contacts. At the top of your screen you will see the Back button which will save the contacts and take you to the Main Menu.

Underneath will be the list of contacts if you have any. This list will first show you a dot indicating whether the contact is valid (red dot means invalid, green dot means valid), then the id of the contact and finally the name of the contact.\
IDs must be integers between 1 and 65500 to be valid. Any contacts that have an ID of zero will be discarded.\
Names must not consist only of digits and whitespaces.

Finally, there is the Add Contact button, which adds an empty contact to the bottom of the list.

The contact list is sorted alphabetically when saving.

## Config
In this screen you can configure some variables to control the behavior and appearance of DMail. For a list and description of variables, refer to the [Configuration](.#Configuration) section. This screen opens on your first launch of DMail.

**Boolean** variables will have a switch. red/left means false, green/right means true.\
**Number** variables will have a number input. You can type digits to add a digit to the back, press backspace to remove the last digit or press delete to reset the input to zero.\
The lookup server list will have a series of number inputs, where each input controls one server. In this menu, you can add up to 9 servers to this list. Note that any server with a value of zero will be removed from this list, save for the last element which will not be saved if it is zero.\

The rotating icon is just for show.

At the bottom of the screen you will see the Save button, which will save the config and take you to the main menu. It is disabled if the main server is not set.\
You will also see the Cancel button, which will discard any config changes and take you to the main menu. If there is no valid configuration to go back to, this button will be replaced by an instruction.

# Configuration
DMail offer two ways of configuring it:

**UI**: In the main menu, you will find the Config button. It will take you to the configuration screen. Here, you can edit some settings.

**The config.yaml file**: This file can be located at *.data/dmail/config.yaml*. Here you can manually edit all variables with full control.

| config.yaml name | UI name | Type | Description |
| ------- | ------- | ------- | ------- |
| drawInvisibleCharacters | draw whitespaces | boolean | If true, spaces and line breaks will be rendered visibly. |
| showImageAttachments | draw images | boolean | If true, .nft file attachments will be drawn as images. If false, their filename will be displayed. |
| mainServer | main server | number | The id of the ftp server that messages are posted to. This should be a positive integer. |
| servers | lookup servers | list of numbers | A list of server ids. When the message list is opened, an ftp list request is sent to each of these servers to check if the user has new messages. In the UI, a maximum of 9 servers can be specified, but more can be added in the config.yaml file. The first entry is the main server by default. |
| initialScreen |  | string | Controls the screen that is shown when opening DMail. Can be one of the following values: **list**: The message list (default). **compose**: the new message screen. **menu**: the main menu |

# The API
If you want to automate the fetching or sending of DMails, you can use the DMail API. It mirrors the SUCCESS, UNKNOWN_RESPONSE, NO_RESPONSE and ACCESS_DENIED constants from the [[FTP API|ftp#the-api]]. It also offers the following functions:

## fetch
Fetches mails for the used device from the given *server*. All messages and their attachments are stored at .data/dmail/inbox/ and .data/dmail/attachments and are then removed from the server. Returns a list of message objects as they are returned by the [openMail](.#openMail) function.

### Arguments:
- **server**: *number* the server to load mails from.

### Returns
- *table* A table of objects as they are returned by the [openMail](.#openMail) function.

## fetchAttachments
Fetches the *attachments* for the given *mail* from the given *server*, unless it exists locally.\
For every given attachment, the function looks up if it exists locally. If it doesn't, the function retrieves it from the server. If the retrieval is successful, the attachment is deleted from the server.

### Arguments
- **server**: *number* the server to load attachments from.
- **mail**: *string* the ID of the mail
- **attachments**: *table* a list of strings that specify the file name of the attachment.

## fetchLocal
Fetches messages stored locally and returns them in a list.

### Returns
- *table* a list of objects as they are returned by the [openMail](.#openMail) function

## openMail
Opens a specified *mail* and returns an object with information on it. If the message was fetched from the *server*, the message will be stored locally and the remote file will be deleted.

### Arguments
- **server**: *number* the server to fetch the mail from. If 0, the message can only be loaded locally.
- **mail**: *string* the ID of the mail to be opened.

### Returns
- *table*: An object containing the following fields:
  - **attachments**: *table* a list of strings that specify an attachment filename
  - **body**: *string* the body of the message, that is the text that was written in it
  - **id**: *string* the given ID of the message
  - **sender**: *number* the ID of the sender of the message
  - **server**: *number* the server this mail was fetched from
  - **subject**: *string* the subject line of the message

## send
Sends a message to the given *server*.

### Arguments
- **server**: *number* the ID of the server to send the message to.
- **recipient**: *number* the ID of the recipient
- **subject**: *string* The subject line
- **body**: *string* The message body, that is the text to be displayed
- **attachments**: *table* A list of strings specifying paths to files that should be uploaded as attachments

### Returns
- *table* A list of statuses. The first element specifies whether the mail file was sent successfully, each following element specifies whether each attachment was sent successfully. See [[FTP Statuses|ftp#statuses]] for more information.
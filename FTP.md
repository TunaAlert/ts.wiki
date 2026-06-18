# About
This program is used to send files between devices. One device acts as a host listening for requests, and other devices can act as clients sending requests to that host.

# Commands
## ftp delete
The program will request for a specified file or directory to be deleted. If the host doesn't offer write permissions, the file or directory doesn't exist or the remote path is [invalid](.#Requests), the server will deny the request.

### Syntax
`ftp delete <host> <path>`

Here, *host* is the numeric ID of the host from which the file should be deleted. *path* must be a relative path to a file or directory.
 files.

## ftp host
The program will act as a host listening for requests. Access can be restricted to a certain directory and permissions can be set to read-only or write-only if desired.

### Syntax
`ftp host` or\
`ftp host <dir>` or\
`ftp host <dir> <flags>`

Here, *dir* is a path to a relative or absolute directory. By default, the current working directory is used. *flags* can be set to r for read-only mode, w for write-only mode, or rw for no restriction (default).

### Actions and permissions
Every action needs certain permissions from the host.
| Action | Permissions required |
| ------- | ------- |
| delete | write |
| list | read |
| pull | read |
| pulldir | read |
| push | write |
| pushdir | write |

## ftp list
The program will request a list of files on the server. The list will be non-recursive. If the host doesn't offer read permissions, the directory doesn't exist or the remote path is [invalid](.#Requests), the server will deny the request.

### Syntax
`ftp list <host>` or\
`ftp list <host> <dir>`

Here, *host* is the numeric ID of the host of which the file list should be requested. If *dir* is specified, the host will list files and directories in that directory. It must be a relative path.

## ftp pull
The program will request to download a file from the host. If the host doesn't offer read permissions, the file doesn't exist or the remote file path is [invalid](.#Requests), the server will deny the request.

### Syntax
`ftp pull <host> <file>` or\
`ftp pull <host> <file> <name>`

Here, *host* is the numeric ID of the host the file should be downloaded from. *file* is the relative path to the file that should be downloaded. If *name* is specified, the file will be saved under that name. It may be a relative or absolute path. By default, the file name of the downloaded file is used.

## ftp pulldir
The program will request to recursively download all files in a directory from the host. If the host doesn't offer read permissions, the directory doesn't exist or the remote path is [invalid](.#Requests), the server will deny the request.

### Syntax
`ftp pulldir <host> <dir>` or\
`ftp pulldir <host> <dir> <path>`

Here, *host* is the numeric ID of the host the files should be downloaded from. *dir* is the relative or absolute path to the directory of which the files should be downloaded. If *path* is specified, the host will save the files under <path>/<filename> where filename is the name of each file. It may be a relative or absolute path.

## ftp push
The program will request to upload a file to the host. If the host doesn't offer write permissions or the remote file path is [invalid](.#Requests), the server will deny the request.

### Syntax
`ftp push <host> <file>` or\
`ftp push <host> <file> <name>`

Here, *host* is the numeric ID of the host the file should be uploaded to. *file* is the relative or absolute path to the file that should be uploaded. If *name* is specified, the file will be saved under that name on the host. It must be a relative path. By default, the file name of the uploaded file is used.

## ftp pushdir
The program will request to recursively upload all files in a directory to the host. If the host doesn't offer write permissions or the remote path is [invalid](.#Requests), the server will deny the request.

### Syntax
`ftp pushdir <host> <dir>` or\
`ftp pushdir <host> <dir> <path>`

Here, *host* is the numeric ID of the host the files should be uploaded to. *dir* is the relative or absolute path to the directory of which the files should be uploaded. If *path* is specified, the host will save the files under <path>/<filename> where filename is the name of each file. It must be a relative path.

# The API
If you want to use ftp in one of your programs, you can require the ftp API. It offers some functions and constants that are useful for sharing

## Constants
- **UNKNOWN_RESPONSE** = 1: the host responded with an unknown response. This is likely due to a version mismatch.
- **SUCCESS** = 2: the execution was successful.
- **NO_RESPONSE** = 3: the host didn't respond in time.
- **ACCESS_DENIED** = 4: the host denied the request.

## Requests
Requests must meet a few conditions to be valid.
- The host ID must be a positive integer.
- Remote paths must not contain two consecutive periods as this might lead to files outside a directory restriction being accessed.
- On push and pull requests, the remote path must lead to an existing file.
- On pushdir, pulldir and list requests, the path must lead to an existing directory.

## Deny reasons
When a host responds with ACCESS_DENIED, a reason will be given in form of a string. Here is a list of possible reasons and what they mean.
- "forbidden": the remote path may refer to a file outside the hosted directory.
- "permissions": the host doesn't grant permissions for the requested action.
- "nonexistent": the file or directory in the remote path doesn't exist (read operations only).
- "dir": the request tried to perform a file operation on a directory
- "file": the request tried to perform a directory operation on a file

## Functions
### delete
The program will request for a file to be deleted from the server.

#### Arguments
- **host**: *number* The numeric ID of the host the file should be deleted from. Must be a positive integer.
- **fileOrDir**: *string* The relative path to the file or directory to be deleted.

#### Returns
- *number* The status (see [constants](.#Constants))

***

### host
The program will yield and act as a host listening for requests. Access can be restricted to a certain directory and permissions can be set to read-only or write-only if desired.

#### Arguments
- **folder**: *string* A path to the folder that access should be restricted to. If this folder doesn't exist, it will be created on the first push or pushdir request. If omitted, will default to the current working directory.
- **readperm**: *boolean* If true, read permissions will be granted. If omitted, it will default to true.
- **writeperm**: *boolean* If true, write permissions will be granted. If omitted, it will default to true.

***

### list
The program will request a list of files on the server. The list will be non-recursive.

#### Arguments
- **host**: *number* The numeric ID of the host. Must be a positive integer.
- **dir**: *string* The path to the directory of which the contents should be listed. If omitted, it will default to the hosts accessible root.

#### Returns
- *number* The status (see [constants](.#Constants))
- *nil* **or** *table* A list of strings representing file and directory names. All directories in this list will end in a "/" character.

***

### pull
The program will request to download a file from the server.

#### Arguments
- **host**: *number* The numeric ID of the host. Must be a positive integer.
- **file**: *string* The relative path of the file to be downloaded. Must be a [valid](.#Requests) file.
- **name**: *string* The relative or absolute path the file should be saved at. This path must not lead to a directory or be read-only.

#### Returns
- *number* The status (see [constants](.#Constants))
- *nil* **or** *string* The server response if status is UNKNOWN_RESPONSE or the deny reason if status is ACCESS_DENIED

***

### pulldir
The program will request to recursively download the files in a directory from the server.

#### Arguments
- **host**: *number* The numeric ID of the host. Must be a positive integer.
- **dir**: *string* The relative path of the directory to download files from. Must be a [valid](.#Requests) directory.
- **name**: *string* The relative or absolute path the directory the files should be saved at. This path must not lead to a file or be read-only.

#### Returns
- *table* A list of how often each status was returned (see [constants](.#Constants)). The status code will be the key, the count the value.
or
- *number* A status if the file list couldn't be retrieved.

***

### push
The program will request to upload a file to the server.

#### Arguments
- **host**: *number* The numeric ID of the host. Must be a positive integer.
- **file**: *string* The relative or absolute path of the file to be uploaded.
- **name**: *string* The relative path the file should be saved at on the server. Must be a [valid](.#Requests) file.

#### Returns
- *number* The status (see [constants](.#Constants))
- *nil* **or** *string* The server response if status is UNKNOWN_RESPONSE or the deny reason if status is ACCESS_DENIED

***

### pushdir
The program will request to recursively upload the files in a directory to the server.

#### Arguments
- **host**: *number* The numeric ID of the host. Must be a positive integer.
- **dir**: *string* The relative or absolute path of the directory of which the files should be recursively uploaded.
- **name**: *string* The relative path the of the directory the files should be saved in on the server. Must be a [valid](.#Requests) directory.

#### Returns
- *table* A list of how often each status was returned (see [constants](.#Constants)). The status code will be the key, the count the value.

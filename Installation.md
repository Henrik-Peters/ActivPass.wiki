## Download
You can get the latest stable release from GitHub Releases:

[https://github.com/Henrik-Peters/ActivPass/releases](https://github.com/Henrik-Peters/ActivPass/releases)

## Install
The executable can be placed anywhere, but it makes sense to
restrict the write permissions to the executable. The executable
will only run on win-x64. A reasonable path for the application is:

`C:\Program Files\ActivPass\ActivPass.exe`

For normal users without admin rights, write access to the application
in the file system should be prohibited. This is recommended for security
reasons to prevent manipulation of the executable. For quick access, a
shortcut on the desktop or in the Start menu is useful.

The .Net environment is required for execution, the corresponding version
can be found in the readme. You may need to install the corresponding
.Net environment version additionally.

**The following checklist summarizes the installation points:**
* Install the application in the recommended path
* Restrict write permissions in the file system for normal users
* Create desktop or start menu link for easy access
* Install .Net environment when needed
* Verify the file checksum

## Verify
After the installation it is recommended to check the file hash to exclude
manipulations of the executable. Get the file hash of the local installation
by using the following commands on the command line or in Power Shell:

```powershell
cd "C:\Program Files (x86)\ActivPass"
certutil -hashfile "ActivPass.exe" SHA256
```

Compare the file hash with the specification in the release details on GitHub.
Both hashes must match for the application to match the original file.
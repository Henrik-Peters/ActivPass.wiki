## Container unlocking
To access or edit the data in a container, the container must be _opened_.
This process is called `unlocking` in ActivPass. When unlocking a container,
technically the master password is used to decrypt the data and make it
available in memory. Analag to this, encrypting and saving the container
is called `locking`. When you start ActivPass you will see the login view
which is used to unlock the container data:

[[https://raw.githubusercontent.com/wiki/Henrik-Peters/ActivPass/images/login-screen.svg|width=900px]]

First you have to select the container you want to unlock from the container
selection dropdown. After entering the master password, the unlock process
is initiated either with the login button or enter key. If the decryption
fails, this is also displayed in this view.

## Main controls
In the container view you can see all password entries. Newly created containers
do not have password entries yet. An empty container view looks like this:

[[https://raw.githubusercontent.com/wiki/Henrik-Peters/ActivPass/images/empty-container.svg|width=900px]]

In the upper bar there are control elements. The menu button opens the main menu.
The search box can be used to filter password entries in the view. The search text
must only approximately match the names of the entries, it is not an exact search.
With the two "Add Secret" buttons you can create the first password entry.

## Main menu
The main menu contains the following commands:

[[https://raw.githubusercontent.com/wiki/Henrik-Peters/ActivPass/images/menu-overview.svg|width=500px]]

The following table describes all commands that can be called directly from the
main menu. Note that some commands refer to the currently unlocked container:

| Command           | Description                                        |
|:------------------|:---------------------------------------------------|
| Lock              | Encrypt and store container data                   |
| Import            | Add password entries via csv file                  |
| Export            | Save password entries as plaintext csv file        |
| Generate password | Show the standalone view of the password generator |
| New container     | Call the dialog for creating a new container       |
| Edit container    | Show settings for the current container            |
| Backup            | Save the container data as an encrypted file       |
| Settings          | Changing the global ActivPass application settings |
| Exit              | Exit the application                               |
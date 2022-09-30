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
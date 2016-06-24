####Generating the keys:

    $ ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
    Generating public/private rsa key pair.
    Enter file in which to save the key (/home/user/.ssh/id_rsa): key_name
    $ mv key_name* ~/.ssh

####Add the public key to the Github account:

Open the public key:

    $ gedit ~/.ssh/key_name.pub

- Copy the content. In the top right corner of any page, click your profile photo, then click ___Settings___;

- In the user settings sidebar, click ___SSH and GPG keys___;

- Click ___New SSH key___;

- Paste and click ___Add SSH key___.

####Delete the public key:

    $ rm ~/.ssh/key_name.pub

####Add the private key identity to the ssh-agent:

___Before start commiting, you'll need to do this once in the current session___ (it's preferable to put in a script to initialize every time you log in a session):

    $ eval "$(ssh-agent -s)"
    $ ssh-add ~/.ssh/key_name
    Enter passphrase for /home/user/.ssh/key_name:
    Identity added: /home/user/.ssh/key_name (/home/user/.ssh/key_name)

Note: ___If you not add the key to the agent you'll not be able to upload files to the project!!___

If you want to list the keys managed by the agent (optional):

    $ ssh-add -l

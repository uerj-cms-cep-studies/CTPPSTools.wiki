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

####Allow the private key identity to be managed by the ssh-agent:

Do this ___every time you log in your local account___ (or put in a script)

    $ eval "$(ssh-agent -s)"
    $ ssh-add ~/.ssh/key_name
    Enter passphrase for /home/user/.ssh/key_name:
    Identity added: /home/user/.ssh/key_name (/home/user/.ssh/key_name)

Note: Without this you'll not be able to download/upload files.

If you want to list the keys managed by the agent (optional):

    $ ssh-add -l

or remove all keys from the agent (caution!!):

    $ ssh-add -D

Note: If you remove the key from the agent, you will not have the permissions to upload files anymore (unless you add the key to the agent again).
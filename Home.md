##___Welcome to the CTPPSTools wiki!___

####Starting a project:

- Log in the github account (___uerj-cms-cep-studies___) and create a new repository (___CTPPSTools___ in this example).

####Uploading files from a local directory:

 If you want to upload files/folders from your local ___foobar___ directory

    $ cd /some/path/foobar

1) Do this ___once___:

    $ git init
    $ git remote add origin git@github.com:uerj-cms-cep-studies/CTPPSTools.git

2) To select a file:

    $ git add filename

or a folder:

    $ git add foldername

or everything inside the ___current___ directory:

    $ git add .

3) and then:

Note: You'll be asked to enter the ___ssh key passphrase___:

    $ git commit -m "some relevant message here"
    $ git push -u origin master

####Downloading the project:

    $ cd /any/path/you/want/in/your/computer

You'll be asked to enter the ___ssh key passphrase___:

    $ git clone git@github.com:uerj-cms-cep-studies/CTPPSTools.git

####Editing files and uploading:

    $ cd CTPPSTools

Edit the files/directories you want (or create new ones), and then do steps 2-3 above.

####Removing files from project's directory:

    $ cd CTPPSTools

To select a file:

    $ git rm filename

or a folder (recursively):

    $ git rm -r foldername

and then:

    $ git commit -m "some message"
    $ git push -u origin master
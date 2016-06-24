##___Welcome to the CTPPSTools wiki!___

####Starting a project:

- Log in the github account (___uerj-cms-cep-studies___) and create a new repository (___CTPPSTools___ in this example).

####Uploading files from your local ___foobar___ directory to the project's directory:

    $ cd /home/user/foobar

Do this ___once___:

    $ git init
    $ git remote add origin git@github.com:uerj-cms-cep-studies/CTPPSTools.git

To select a file:

    $ git add filename

or a folder:

    $ git add foldername

or everything inside ___foobar___ directory:

    $ git add .

and then:

    $ git commit -m "some relevant message here"
    $ git push -u origin master

####Downloading the project:

    $ git clone git@github.com:uerj-cms-cep-studies/CTPPSTools.git

####Removing files from project's directory:

Go to ___foobar___ directory:

    $ cd /home/user/foobar

To select a file:

    $ git rm filename

or a folder (recursively):

    $ git rm -r foldername

and then:

    $ git commit -m "some message"
    $ git push -u origin master
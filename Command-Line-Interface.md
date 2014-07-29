* `bourbon help`
* `bourbon install`
* `bourbon update`

Flags:
* `--help` `-h`
* `--path`
* `--force`
* `--version` `-v`

## Install

    # Install bourbon into current directory
    $ bourbon install
    
    # Or install bourbon into a specific directory
    $ bourbon install --path ./stylesheets/sass/

This will generate a folder called `bourbon` containing all the mixins and other necessary bourbon files. It is recommended not to add or modify the bourbon files so that you can update bourbon easily.

## Force Install
    
    # Force install/overwrite in current directory
    $ bourbon install --force

    # Force install/overwrite in specific directory
    $ bourbon install --force --path ./stylesheets/sass/

## Update
This will delete the bourbon directory and regenerate it.

    # Update current directory
    $ bourbon update
    
    # Update a specific directory
    $ bourbon update --path ./stylesheets/sass/

## Note: Keep the gem up-to-date
The *Bourbon command line tools* pull the files from the Bourbon gem. So you'll need to keep the gem up to date.

    $ gem update bourbon
    $ bourbon update --path ./stylesheets/sass/
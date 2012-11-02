* `bourbon help`
* `bourbon install`
* `bourbon update`

Flags:
* `--help` `-h`
* `--path`
* `--force`
* `--version` `-v`

###Install bourbon:

    # Install bourbon into current directory
    bourbon install
    
    # Or install bourbon into a specific directory
    bourbon install --path ./stylesheets/sass/

This will generate a folder called `bourbon` containing all the mixins and other necessary bourbon files. It is recommended not to add or modify the bourbon files so that you can update bourbon easily.

### Force Install Bourbon
Force install/overwrite in current directory
    bourbon install --force

Force install/overwrite in specific directory
    bourbon install --force --path ./stylesheets/sass/

### Updating Bourbon
This will delete the bourbon directory and regenerate it.

    # Update current directory
    bourbon update
    
    # Update a specific directory
    bourbon update --path ./stylesheets/sass/
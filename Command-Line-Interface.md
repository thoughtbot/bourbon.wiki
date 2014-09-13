### Commands

* `bourbon help`
* `bourbon install`
* `bourbon update`

### Flags

* `--help` or `-h`
* `--path`
* `--force`
* `--version` or `-v`

### Install

Install the Bourbon library into the _current_ directory:

```bash
bourbon install
```

Or install Bourbon into a _specific_ directory:

```bash
bourbon install --path ./stylesheets/sass/
```

This generates a `bourbon` directory with all of the necessary files. It’s not recommended to add or modify the Bourbon files so that you can update them easily.

### Force install
    
Force install (overwrite) the Bourbon library into the _current_ directory:

```bash
bourbon install --force
```

Or force install (overwrite) Bourbon into a _specific_ directory:

```bash
bourbon install --force --path ./stylesheets/sass/
```

### Update

This will delete the Bourbon files from the _current_ directory and regenerate it:

```bash
bourbon update
```

You can also update a _specific_ directory:

```bash
bourbon update --path ./stylesheets/sass/
```

### Keeping the gem up-to-date

The Bourbon command line interface pulls the files from the Bourbon gem. So you’ll need to keep the gem up-to-date:

```bash
gem update bourbon
```

```bash
bourbon update --path ./stylesheets/sass/
```

You can check what version of the Bourbon gem you have by running:

```bash
bourbon -v
```
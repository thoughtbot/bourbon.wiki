To create an alias (shortcut) for the Bourbon-specific `sass --watch ...` command, follow these steps:

1. Create an `~/.aliases` dotfile:

  ```bash
  touch ~/.aliases
  ```

2. Add the following line to your new `~/.aliases` dotfile:

  ```bash
  alias bw='sass --watch stylesheets/sass:stylesheets -r ./stylesheets/sass/bourbon/lib/bourbon.rb'
  ```

3. Add the following line to `~/.bashrc` to load the `.aliases` file:

  ```bash
  source ~/.aliases
  ```

4. Restart your terminal. Now from the command line run:

  ```bash
  bw
  ```

  If successful, the Bourbon-specific `sass --watch ...` command should have been executed.
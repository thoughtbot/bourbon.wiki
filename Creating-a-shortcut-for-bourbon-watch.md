To create an alias (shortcut) for the bourbon `sass --watch...` command, follow the steps provided below.

1. Create an ~/.aliases dotfile:

        touch ~/.aliases

1. Add the following line to ~/.bashrc to load the .aliases file

        source ~/.aliases  # get aliases

1. Add the following to your new ~/.aliases dotfile:

        alias bw='sass --watch stylesheets/sass:stylesheets -r ./stylesheets/sass/bourbon/lib/bourbon.rb'

1. Restart terminal. Now from the command line run:

        bw

If successful, the `sass --watch...` command should have been executed.
####Install

    gem install bourbon

Install Bourbon into the current directory by generating the `bourbon` folder:

    bourbon install

<small>The generated folder will contain all the mixins and other necessary Bourbon files.   
It is recommended not to add or modify the Bourbon files so that you can update Bourbon easily.</small>

#### Sass Watch
*Sass Watch:* To output properly, Bourbon must be explicitly required (`-r`) by Sass at the command line:

    # Example (project root directory)
    sass --watch stylesheets/sass:stylesheets -r ./stylesheets/sass/bourbon/lib/bourbon.rb

Lastly, import the mixins at the beginning of your stylesheet(s):

    @import 'bourbon/bourbon';

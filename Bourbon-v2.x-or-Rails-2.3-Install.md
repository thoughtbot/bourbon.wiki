1. Install the Bourbon gem:

  ```bash
  gem install bourbon
  ```

2. Install the Bourbon library into the current directory:

  ```bash
  bourbon install
  ```

  **Pro Tip:** You can specify a target directory using the `path` flag:

  ```bash
  bourbon install --path my/custom/path/
  ```

3. Setup Sass compiling (to output properly, Bourbon v2.x must be explicitly required using the `-r` flag with Sass):

  ```bash
  # Example, you may need to change the paths to fit your project
  sass --watch stylesheets/sass:stylesheets -r ./stylesheets/sass/bourbon/lib/bourbon.rb
  ```

4. Import Bourbon at the beginning of your stylesheet:

  ```scss
  @import "bourbon/bourbon";
  ```

  It is recommended not to add or modify the Bourbon files so that you can update Bourbon easily.
1. Add Bourbon to your Gemfile:

  ```ruby
  gem 'bourbon'
  ```

2. Then run:

  ```bash
  bundle install
  ```

3. Run the rake task:

  For Rails 3.0.x you must run the installation rake task. You should run this task every time a new version of Bourbon is released.

  This will copy the Sass files into your project’s `public/stylesheets/sass` directory.

  ```bash
  rake bourbon:install
  ```

5. Import Bourbon at the beginning of your stylesheet:

  ```scss
  @import "bourbon/bourbon";
  ```

  *Optional*: If you use a non-standard location for your Sass files, you can specify the path as an argument to the install task:

  ```bash
  rake bourbon:install[app/stylesheets]
  ```
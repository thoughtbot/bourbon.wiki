You should be able to pull Bourbon in right from the gem. We’ve added Bourbon to the `sass.load_paths`.

See relevant pull-request: https://github.com/thoughtbot/bourbon/pull/161

### Installation

1. Add Bourbon to your Gemfile:

  ```ruby
  gem 'bourbon'
  ```

2. Import Bourbon at the beginning of your stylesheet:

  ```scss
  @import "bourbon";
  ```

3. Restart your app and you should be good to go!

*Note*: needs testing

### Demo

[@runemadeson](https://github.com/runemadsen) was kind enough to setup a demo repo demonstrating Bourbon and Neat with Sprockets and the `sinatra-asset-pipeline` gem. https://github.com/runemadsen/sinatra-asset-pipeline-bourbon-neat
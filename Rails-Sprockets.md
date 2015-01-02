Bourbon needs your project’s Sass files to be imported in a specific order to function properly. Therefore, you should **remove** the Sprockets directive in `application.scss`:

```ruby
*= require_tree .
```
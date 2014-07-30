Bourbon needs your project’s Sass files to be imported in a specific order to function properly. Therefore, you will need to disable the `require_tree` sprocket directive.

Delete the following sprocket directive in `application.css.scss`:

```ruby
*= require_tree .
```
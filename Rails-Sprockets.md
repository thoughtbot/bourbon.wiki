Bourbon needs your project's sass files to be imported in a specific order to function properly.  
Therefore, you will need to disable the `require\_tree` sprocket directive.

Delete the following sprocket directive in application.css.scss

    *= require_tree .
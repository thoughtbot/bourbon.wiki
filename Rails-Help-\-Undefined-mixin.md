#### Help, I’m getting an `undefined mixin` error

If you just installed Bourbon and you’re getting an `undefined mixin` error, you may have a caching issue.

Try this:

1. `$ bundle install`
2. Restart your Rails server  
3. Open the SCSS file containing the troublesome mixin. Comment out the mixin. Save the file.  
4. Refresh your app in the browser. If the site renders normally, proceed.  
5. Uncomment the mixin from step 3. Save file.
6. Refresh your app in the browser. Mixin should be working now.

    
    
### Help, I'm getting an `undefined mixin...` error

If you just installed bourbon and you're getting an `undefined mixin...` error, you may have a cacheing issue.

Try this:

1. $ bundle install
1. Restart your rails server  
1. Open the scss file containing the troublesome mixin. Comment out the mixin. Save the file.  
1. Refresh your app in the browser. If the site renders normally, proceed.  
1. Uncomment the mixin from step 3. Save file.
1. Refresh your app in the browser. Mixin should be working now.

    
    
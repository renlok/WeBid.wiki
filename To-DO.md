- Convert all mysql_ to use db class
- Add error handler function to db class
- Convert all admin options that should be change to be stored as bool values
- look into changing emails, make them editable via admin, do we really need html/text option now?
- make site work with javascript disabled
- <s>Give admin a BIG RED WARNING when they set fees but dont set anyway for users to pay</s>
- clean up membertypes the code for them is horrible
- Remember language change made while logged out after you log in
- add more/better anti-spam tools
- have a method to deal with invoices if auction has been deleted
- ability to edit gallery in admin
- ability to add auctions and users in admin
- make a list of all inputs that should be consistently cleaned and make sure they all are
- <s>make sure ctime() is used instead of time() when needed - times should be stored in time() format but displayed in ctime()</s>
- When going to pay for an item and no payment gateways have been setup by buyer dont just give them a blank page (http://www.webidsupport.com/forums/showthread.php?8203-Ok-enough-of-this!)
- group items you need to pay for by seller + give option to pay for all
- ability to translate countries (http://www.webidsupport.com/forums/showthread.php?7872-Countries-list-translation&p=39598&viewfull=1#post39598) && move cache file to cache folder no language
- add option for users to follow other users + get emails each time they add a listing
- add option for admin to be notified each time something is listed
- SEO friendly URLs
- option to edit VAT % in admin (order_print.php)
- option for admins to be notified if a user registers that meets curtain criteria
- **option to report an auction**
- organise the error log so the same error doesn't show twice
- admin/viewuserips.php add a warning if user doesn't exist

- http://www.webidsupport.com/forums/showthread.php?8034-Buy-now-only-with-multiple-items-progress
- http://www.webidsupport.com/forums/showthread.php?7777-WeBid-1-1-1-Fixes-amp-Bug-Fixes/page5

BUGS

2. There is no way to pay multiple invoices at once. Neither is there a way for a seller to send an invoice.
It is essential that sellers be able to send/update invoices in the event that they combine shipping charges for multiple purchases.

I have found lots of bugs with Buy Now feature: When I'm setup my auction, and set start price = buy now price, system shows that buy now price can not be lower than start price. But, in fact, its equal, not lower.
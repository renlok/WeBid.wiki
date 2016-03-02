#Todo List#
Bold items are what is 100% coming to next release

##Started##
- SEO friendly URLs - (The basic functions to add this have been added, but not tested)
- have a method to deal with invoices if auction has been deleted - needs testing
- clean up membertypes the code for them is horrible (whats left needs to be moved to its own function)
- **Better organise the file structure, especially the include folder**
- **Convert all admin options that should be change to be stored as bool values**
- **Clean up database make every table use a set standard**

##Not started##
### Features ###
- add more/better anti-spam tools
- ability to edit gallery in admin
- ability to add auctions and users in admin
- **When going to pay for an item and no payment gateways have been setup by buyer dont just give them a blank page (http://www.webidsupport.com/forums/showthread.php?8203-Ok-enough-of-this!)**
- **group items you need to pay for by seller + give option to pay for all**
- ability to translate countries (http://www.webidsupport.com/forums/showthread.php?7872-Countries-list-translation&p=39598&viewfull=1#post39598) && move cache file to cache folder no language
- add option for users to follow other users + get emails each time they add a listing
- add option for admin to be notified each time something is listed
- option to edit VAT % in admin (order_print.php)
- option for admins to be notified if a user registers that meets curtain criteria
- **option to report an auction**
- organise the error log so the same error doesn't show twice
- make the email class an extension of the template compile so email template can have full template functionality (probably not worth doing until the template system is overhaulled)

### Cleanup ###
- **Add error handler function to db class**
- **Make sure all functions classes comply to [PSR-2 guidelines](https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-2-coding-style-guide.md)**
- Move buy it now only and bid + buy it now to there own auction type so I can easily sort out the code in the cron and make it much simpler to deal with new auction types
- look into changing emails, make them editable via admin, do we really need html/text option now?
- make site work with javascript disabled
- make a list of all inputs that should be consistently cleaned and make sure they all are
- change template system to something like twig (more reliable, more features can extend it better) (probably http://dwoo.org/)
- Change the date/times stored in consistent format use something like carbon to deal with them better

##Done:##
- <s>make sure ctime() is used instead of time() when needed - times should be stored in time() format but displayed in ctime()</s>
- <s>Convert all mysql_ to use db class</s>
- <s>Give admin a BIG RED WARNING when they set fees but dont set anyway for users to pay</s>
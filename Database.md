
<!--
Table structure for `webid_accesseshistoric`
-->

{| class="wikitable" style="text-align:center;"
|+'''webid_accesseshistoric'''
|-
! Type
 | char(2)
 | char(4)
 | int(11)
 | int(11)
 | int(11)
|-
! Null
 | NO
 | NO
 | NO
 | NO
 | NO
|-
! Default
 | 
 | 
 | 0
 | 0
 | 0
|-
! Extra
 | 
 | 
 | 
 | 
 | 
|}


<!--
Table structure for `webid_accounts`
-->

{| class="wikitable" style="text-align:center;"
|+'''webid_accounts'''
|-
! Type
 | int(7)
 | varchar(20)
 | tinytext
 | text
 | varchar(15)
 | varchar(16)
 | double(6,2)
 | int(3)
 | int(2)
 | int(2)
 | int(4)
|-
! Null
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
|-
! Default
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
|-
! Extra
 | auto_increment
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
|}


<!--
Table structure for `webid_adminusers`
-->

{| class="wikitable" style="text-align:center;"
|+'''webid_adminusers'''
|-
! Type
 | int(11)
 | varchar(32)
 | varchar(60)
 | varchar(5)
 | varchar(8)
 | varchar(14)
 | int(2)
 | text
|-
! Null
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | YES
|-
! Default
 | 
 | 
 | 
 | 
 | 
 | 
 | 0
 | 
|-
! Extra
 | auto_increment
 | 
 | 
 | 
 | 
 | 
 | 
 | 
|}


<!--
Table structure for `webid_auccounter`
-->

{| class="wikitable" style="text-align:center;"
|+'''webid_auccounter'''
|-
! Type
 | int(11)
 | int(11)
|-
! Null
 | NO
 | NO
|-
! Default
 | 0
 | 0
|-
! Extra
 | 
 | 
|}


<!--
Table structure for `webid_auctions`
-->

{| class="wikitable" style="text-align:center;"
|+'''webid_auctions'''
|-
! Type
 | int(32)
 | int(32)
 | varchar(255)
 | varchar(255)
 | varchar(14)
 | text
 | tinytext
 | int(11)
 | int(11)
 | double(16,2)
 | double(16,2)
 | double(16,2)
 | double(16,2)
 | double(16,2)
 | char(1)
 | varchar(7)
 | double(8,2)
 | char(1)
 | tinytext
 | char(1)
 | varchar(14)
 | double(16,2)
 | int(1)
 | tinyint(1)
 | int(11)
 | int(1)
 | int(11)
 | int(11)
 | int(11)
 | enum('y','n','s')
 | tinytext
 | enum('y','n')
 | enum('y','n')
 | enum('y','n')
 | enum('y','n')
 | double(16,2)
 | enum('y','n')
 | enum('y','n')
|-
! Null
 | NO
 | YES
 | YES
 | YES
 | YES
 | YES
 | YES
 | YES
 | YES
 | YES
 | YES
 | YES
 | YES
 | YES
 | YES
 | YES
 | NO
 | YES
 | YES
 | YES
 | YES
 | YES
 | YES
 | YES
 | YES
 | YES
 | NO
 | NO
 | NO
 | NO
 | YES
 | NO
 | NO
 | NO
 | NO
 | YES
 | NO
 | NO
|-
! Default
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 0.00
 | 0.00
 | 0.00
 | 0.00
 | 0.00
 | 
 | 
 | 0.00
 | 
 | 
 | 
 | 
 | 0.00
 | 0
 | 
 | 
 | 0
 | 0
 | 0
 | 0
 | n
 | 
 | n
 | n
 | n
 | n
 | 0.00
 | n
 | y
|-
! Extra
 | auto_increment
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
|}


<!--
Table structure for `webid_banners`
-->

{| class="wikitable" style="text-align:center;"
|+'''webid_banners'''
|-
! Type
 | int(11)
 | varchar(255)
 | enum('gif','jpg','png','swf')
 | int(11)
 | int(11)
 | varchar(255)
 | varchar(255)
 | varchar(255)
 | int(11)
 | int(11)
 | int(11)
 | int(11)
|-
! Null
 | NO
 | YES
 | YES
 | YES
 | YES
 | YES
 | YES
 | YES
 | NO
 | NO
 | NO
 | NO
|-
! Default
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 0
 | 0
 | 0
 | 0
|-
! Extra
 | auto_increment
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
|}


<!--
Table structure for `webid_bannerscategories`
-->

{| class="wikitable" style="text-align:center;"
|+'''webid_bannerscategories'''
|-
! Type
 | int(11)
 | int(11)
|-
! Null
 | NO
 | NO
|-
! Default
 | 0
 | 0
|-
! Extra
 | 
 | 
|}


<!--
Table structure for `webid_bannerskeywords`
-->

{| class="wikitable" style="text-align:center;"
|+'''webid_bannerskeywords'''
|-
! Type
 | int(11)
 | varchar(255)
|-
! Null
 | NO
 | NO
|-
! Default
 | 0
 | 
|-
! Extra
 | 
 | 
|}


<!--
Table structure for `webid_bannersstats`
-->

{| class="wikitable" style="text-align:center;"
|+'''webid_bannersstats'''
|-
! Type
 | int(11)
 | int(11)
 | int(11)
 | int(11)
|-
! Null
 | YES
 | YES
 | YES
 | YES
|-
! Default
 | 
 | 
 | 
 | 
|-
! Extra
 | 
 | 
 | 
 | 
|}


<!--
Table structure for `webid_bannersusers`
-->

{| class="wikitable" style="text-align:center;"
|+'''webid_bannersusers'''
|-
! Type
 | int(11)
 | varchar(255)
 | varchar(255)
 | varchar(255)
|-
! Null
 | NO
 | YES
 | YES
 | YES
|-
! Default
 | 
 | 
 | 
 | 
|-
! Extra
 | auto_increment
 | 
 | 
 | 
|}


<!--
Table structure for `webid_bids`
-->

{| class="wikitable" style="text-align:center;"
|+'''webid_bids'''
|-
! Type
 | int(11)
 | int(32)
 | int(32)
 | double(16,2)
 | varchar(14)
 | int(11)
|-
! Null
 | NO
 | YES
 | YES
 | YES
 | YES
 | YES
|-
! Default
 | 
 | 
 | 
 | 
 | 
 | 0
|-
! Extra
 | auto_increment
 | 
 | 
 | 
 | 
 | 
|}


<!--
Table structure for `webid_categories`
-->

{| class="wikitable" style="text-align:center;"
|+'''webid_categories'''
|-
! Type
 | int(4)
 | int(4)
 | int(8)
 | int(8)
 | int(1)
 | tinytext
 | int(11)
 | int(11)
 | varchar(15)
 | varchar(150)
|-
! Null
 | NO
 | YES
 | NO
 | NO
 | NO
 | YES
 | YES
 | YES
 | YES
 | YES
|-
! Default
 | 
 | 
 | 
 | 
 | 
 | 
 | 0
 | 0
 | 
 | 
|-
! Extra
 | auto_increment
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
|}


<!--
Table structure for `webid_community`
-->

{| class="wikitable" style="text-align:center;"
|+'''webid_community'''
|-
! Type
 | int(11)
 | varchar(255)
 | int(11)
 | varchar(14)
 | int(11)
 | int(1)
|-
! Null
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
|-
! Default
 | 
 | 0
 | 0
 | 0
 | 0
 | 1
|-
! Extra
 | auto_increment
 | 
 | 
 | 
 | 
 | 
|}


<!--
Table structure for `webid_comm_messages`
-->

{| class="wikitable" style="text-align:center;"
|+'''webid_comm_messages'''
|-
! Type
 | int(11)
 | int(11)
 | varchar(14)
 | int(11)
 | varchar(255)
 | text
|-
! Null
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
|-
! Default
 | 
 | 0
 | 
 | 0
 | 
 | 
|-
! Extra
 | auto_increment
 | 
 | 
 | 
 | 
 | 
|}


<!--
Table structure for `webid_counters`
-->

{| class="wikitable" style="text-align:center;"
|+'''webid_counters'''
|-
! Type
 | int(11)
 | int(11)
 | int(11)
 | int(11)
 | int(11)
 | int(11)
|-
! Null
 | YES
 | NO
 | YES
 | NO
 | NO
 | NO
|-
! Default
 | 0
 | 0
 | 0
 | 0
 | 0
 | 0
|-
! Extra
 | 
 | 
 | 
 | 
 | 
 | 
|}


<!--
Table structure for `webid_countries`
-->

{| class="wikitable" style="text-align:center;"
|+'''webid_countries'''
|-
! Type
 | varchar(40)
|-
! Null
 | NO
|-
! Default
 | 
|-
! Extra
 | 
|}


<!--
Table structure for `webid_currentaccesses`
-->

{| class="wikitable" style="text-align:center;"
|+'''webid_currentaccesses'''
|-
! Type
 | char(2)
 | char(2)
 | char(4)
 | int(11)
 | int(11)
 | int(11)
|-
! Null
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
|-
! Default
 | 0
 | 0
 | 0
 | 0
 | 0
 | 0
|-
! Extra
 | 
 | 
 | 
 | 
 | 
 | 
|}


<!--
Table structure for `webid_currentbrowsers`
-->

{| class="wikitable" style="text-align:center;"
|+'''webid_currentbrowsers'''
|-
! Type
 | char(2)
 | varchar(4)
 | varchar(50)
 | int(11)
|-
! Null
 | NO
 | NO
 | NO
 | NO
|-
! Default
 | 0
 | 0
 | 0
 | 0
|-
! Extra
 | 
 | 
 | 
 | 
|}


<!--
Table structure for `webid_currentplatforms`
-->

{| class="wikitable" style="text-align:center;"
|+'''webid_currentplatforms'''
|-
! Type
 | char(2)
 | varchar(4)
 | varchar(50)
 | int(11)
|-
! Null
 | NO
 | NO
 | NO
 | NO
|-
! Default
 | 0
 | 0
 | 0
 | 0
|-
! Extra
 | 
 | 
 | 
 | 
|}


<!--
Table structure for `webid_durations`
-->

{| class="wikitable" style="text-align:center;"
|+'''webid_durations'''
|-
! Type
 | int(11)
 | varchar(30)
|-
! Null
 | NO
 | YES
|-
! Default
 | 0
 | 
|-
! Extra
 | 
 | 
|}


<!--
Table structure for `webid_faqs`
-->

{| class="wikitable" style="text-align:center;"
|+'''webid_faqs'''
|-
! Type
 | int(11)
 | varchar(200)
 | text
 | int(11)
|-
! Null
 | NO
 | NO
 | NO
 | NO
|-
! Default
 | 
 | 
 | 
 | 0
|-
! Extra
 | auto_increment
 | 
 | 
 | 
|}


<!--
Table structure for `webid_faqscategories`
-->

{| class="wikitable" style="text-align:center;"
|+'''webid_faqscategories'''
|-
! Type
 | int(11)
 | varchar(200)
|-
! Null
 | NO
 | NO
|-
! Default
 | 
 | 
|-
! Extra
 | auto_increment
 | 
|}


<!--
Table structure for `webid_faqscat_translated`
-->

{| class="wikitable" style="text-align:center;"
|+'''webid_faqscat_translated'''
|-
! Type
 | int(11)
 | char(2)
 | varchar(255)
|-
! Null
 | NO
 | NO
 | NO
|-
! Default
 | 0
 | 
 | 
|-
! Extra
 | 
 | 
 | 
|}


<!--
Table structure for `webid_faqs_translated`
-->

{| class="wikitable" style="text-align:center;"
|+'''webid_faqs_translated'''
|-
! Type
 | int(11)
 | char(2)
 | varchar(200)
 | text
|-
! Null
 | NO
 | NO
 | NO
 | NO
|-
! Default
 | 
 | 
 | 
 | 
|-
! Extra
 | auto_increment
 | 
 | 
 | 
|}


<!--
Table structure for `webid_feedbacks`
-->

{| class="wikitable" style="text-align:center;"
|+'''webid_feedbacks'''
|-
! Type
 | int(11)
 | int(32)
 | varchar(20)
 | mediumtext
 | int(2)
 | int(15)
 | int(32)
|-
! Null
 | NO
 | YES
 | YES
 | YES
 | YES
 | NO
 | NO
|-
! Default
 | 
 | 
 | 
 | 
 | 
 | 
 | 0
|-
! Extra
 | auto_increment
 | 
 | 
 | 
 | 
 | 
 | 
|}


<!--
Table structure for `webid_fees`
-->

{| class="wikitable" style="text-align:center;"
|+'''webid_fees'''
|-
! Type
 | int(5)
 | double(16,2)
 | double(16,2)
 | enum('flat','perc')
 | double(8,2)
 | varchar(15)
|-
! Null
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
|-
! Default
 | 
 | 0.00
 | 0.00
 | flat
 | 0.00
 | 
|-
! Extra
 | auto_increment
 | 
 | 
 | 
 | 
 | 
|}


<!--
Table structure for `webid_filterwords`
-->

{| class="wikitable" style="text-align:center;"
|+'''webid_filterwords'''
|-
! Type
 | varchar(255)
|-
! Null
 | NO
|-
! Default
 | 
|-
! Extra
 | 
|}


<!--
Table structure for `webid_gateways`
-->

{| class="wikitable" style="text-align:center;"
|+'''webid_gateways'''
|-
! Type
 | text
 | varchar(50)
 | int(1)
 | int(1)
 | varchar(50)
 | varchar(50)
 | int(1)
 | int(1)
 | varchar(50)
 | int(1)
 | int(1)
 | varchar(50)
 | int(1)
 | int(1)
 | varchar(50)
 | int(1)
 | int(1)
|-
! Null
 | YES
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
|-
! Default
 | 
 | 
 | 0
 | 0
 | 
 | 
 | 0
 | 0
 | 
 | 0
 | 0
 | 
 | 0
 | 0
 | 
 | 0
 | 0
|-
! Extra
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
|}


<!--
Table structure for `webid_groups`
-->

{| class="wikitable" style="text-align:center;"
|+'''webid_groups'''
|-
! Type
 | int(5)
 | varchar(50)
 | int(1)
 | int(1)
 | int(15)
 | int(15)
|-
! Null
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
|-
! Default
 | 
 | 
 | 0
 | 0
 | 0
 | 0
|-
! Extra
 | auto_increment
 | 
 | 
 | 
 | 
 | 
|}


<!--
Table structure for `webid_increments`
-->

{| class="wikitable" style="text-align:center;"
|+'''webid_increments'''
|-
! Type
 | int(3)
 | double(16,2)
 | double(16,2)
 | double(16,2)
|-
! Null
 | NO
 | YES
 | YES
 | YES
|-
! Default
 | 
 | 0.00
 | 0.00
 | 0.00
|-
! Extra
 | auto_increment
 | 
 | 
 | 
|}


<!--
Table structure for `webid_logs`
-->

{| class="wikitable" style="text-align:center;"
|+'''webid_logs'''
|-
! Type
 | int(25)
 | varchar(5)
 | text
 | int(11)
 | int(32)
 | varchar(45)
 | int(11)
|-
! Null
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
|-
! Default
 | 
 | 
 | 
 | 0
 | 0
 | 
 | 0
|-
! Extra
 | auto_increment
 | 
 | 
 | 
 | 
 | 
 | 
|}


<!--
Table structure for `webid_maintainance`
-->

{| class="wikitable" style="text-align:center;"
|+'''webid_maintainance'''
|-
! Type
 | int(11)
 | enum('y','n')
 | varchar(32)
 | text
|-
! Null
 | NO
 | YES
 | YES
 | YES
|-
! Default
 | 
 | 
 | 
 | 
|-
! Extra
 | auto_increment
 | 
 | 
 | 
|}


<!--
Table structure for `webid_membertypes`
-->

{| class="wikitable" style="text-align:center;"
|+'''webid_membertypes'''
|-
! Type
 | int(11)
 | int(11)
 | varchar(30)
|-
! Null
 | NO
 | NO
 | NO
|-
! Default
 | 
 | 0
 | 
|-
! Extra
 | auto_increment
 | 
 | 
|}


<!--
Table structure for `webid_messages`
-->

{| class="wikitable" style="text-align:center;"
|+'''webid_messages'''
|-
! Type
 | int(50)
 | int(25)
 | int(25)
 | varchar(50)
 | varchar(20)
 | text
 | int(1)
 | varchar(50)
 | int(1)
 | int(50)
 | int(15)
 | int(1)
|-
! Null
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
|-
! Default
 | 
 | 0
 | 0
 | 
 | 
 | 
 | 0
 | 
 | 0
 | 0
 | 0
 | 0
|-
! Extra
 | auto_increment
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
|}


<!--
Table structure for `webid_news`
-->

{| class="wikitable" style="text-align:center;"
|+'''webid_news'''
|-
! Type
 | int(32)
 | varchar(200)
 | longtext
 | int(8)
 | int(1)
|-
! Null
 | NO
 | NO
 | NO
 | NO
 | NO
|-
! Default
 | 
 | 
 | 
 | 0
 | 0
|-
! Extra
 | auto_increment
 | 
 | 
 | 
 | 
|}


<!--
Table structure for `webid_news_translated`
-->

{| class="wikitable" style="text-align:center;"
|+'''webid_news_translated'''
|-
! Type
 | int(11)
 | char(2)
 | varchar(255)
 | text
|-
! Null
 | NO
 | NO
 | NO
 | NO
|-
! Default
 | 0
 | 
 | 
 | 
|-
! Extra
 | 
 | 
 | 
 | 
|}


<!--
Table structure for `webid_online`
-->

{| class="wikitable" style="text-align:center;"
|+'''webid_online'''
|-
! Type
 | bigint(21)
 | varchar(32)
 | bigint(21)
|-
! Null
 | NO
 | NO
 | NO
|-
! Default
 | 
 | 
 | 0
|-
! Extra
 | auto_increment
 | 
 | 
|}


<!--
Table structure for `webid_pendingnotif`
-->

{| class="wikitable" style="text-align:center;"
|+'''webid_pendingnotif'''
|-
! Type
 | int(11)
 | int(11)
 | int(11)
 | text
 | text
 | text
 | varchar(8)
|-
! Null
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
|-
! Default
 | 
 | 0
 | 0
 | 
 | 
 | 
 | 
|-
! Extra
 | auto_increment
 | 
 | 
 | 
 | 
 | 
 | 
|}


<!--
Table structure for `webid_proxybid`
-->

{| class="wikitable" style="text-align:center;"
|+'''webid_proxybid'''
|-
! Type
 | int(32)
 | int(32)
 | double(16,2)
|-
! Null
 | YES
 | YES
 | YES
|-
! Default
 | 
 | 
 | 0.00
|-
! Extra
 | 
 | 
 | 
|}


<!--
Table structure for `webid_rates`
-->

{| class="wikitable" style="text-align:center;"
|+'''webid_rates'''
|-
! Type
 | int(11)
 | tinytext
 | tinytext
 | char(3)
|-
! Null
 | NO
 | NO
 | NO
 | NO
|-
! Default
 | 
 | 
 | 
 | 
|-
! Extra
 | auto_increment
 | 
 | 
 | 
|}


<!--
Table structure for `webid_rememberme`
-->

{| class="wikitable" style="text-align:center;"
|+'''webid_rememberme'''
|-
! Type
 | int(11)
 | char(32)
|-
! Null
 | NO
 | NO
|-
! Default
 | 0
 | 
|-
! Extra
 | 
 | 
|}


<!--
Table structure for `webid_settings`
-->

{| class="wikitable" style="text-align:center;"
|+'''webid_settings'''
|-
! Type
 | varchar(255)
 | varchar(255)
 | varchar(255)
 | varchar(10)
 | int(1)
 | int(1)
 | int(11)
 | int(1)
 | int(10)
 | int(1)
 | int(11)
 | int(1)
 | varchar(10)
 | varchar(100)
 | int(1)
 | int(1)
 | varchar(255)
 | int(3)
 | int(1)
 | int(11)
 | enum('USA','EUR')
 | text
 | int(1)
 | int(11)
 | int(1)
 | smallint(6)
 | smallint(6)
 | int(11)
 | int(11)
 | int(11)
 | enum('y','n')
 | enum('y','n')
 | enum('y','n')
 | text
 | enum('y','n')
 | text
 | enum('y','n')
 | text
 | varchar(30)
 | char(2)
 | enum('alpha','counter')
 | enum('y','n')
 | text
 | text
 | int(11)
 | enum('always','logged','never')
 | tinytext
 | int(11)
 | enum('y','n')
 | enum('y','n')
 | int(11)
 | int(1)
 | enum('y','n')
 | varchar(255)
 | enum('y','n')
 | int(3)
 | enum('y','n')
 | int(1)
 | enum('y','n')
 | enum('y','n')
 | enum('y','n')
 | int(1)
 | double(16,2)
 | double(16,2)
 | enum('y','n')
 | enum('y','n')
 | enum('y','n')
 | enum('y','n')
 | int(11)
 | int(11)
 | enum('y','n')
 | int(5)
 | int(1)
 | int(11)
 | int(11)
 | enum('y','n')
 | enum('y','n')
 | enum('y','n')
 | text
 | varchar(255)
 | varchar(255)
 | enum('y','n')
 | enum('y','n')
 | enum('y','n')
 | enum('y','n')
 | varchar(40)
 | varchar(40)
 | int(1)
 | int(1)
 | enum('y','n')
 | text
 | enum('y','n')
 | int(3)
 | varchar(255)
 | varchar(255)
 | enum('y','n')
 | text
 | varchar(128)
 | varchar(128)
 | enum('y','n')
 | enum('none','tls','ssl')
 | varchar(128)
 | varchar(128)
 | varchar(128)
 | varchar(128)
 | varchar(128)
|-
! Null
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | YES
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
|-
! Default
 | 
 | 
 | 
 | 
 | 0
 | 0
 | 0
 | 0
 | 15
 | 0
 | 2
 | 0
 | 
 | 
 | 0
 | 0
 | 
 | 0
 | 0
 | 0
 | EUR
 | 
 | 0
 | 0
 | 1
 | 120
 | 120
 | 0
 | 0
 | 0
 | y
 | y
 | y
 | 
 | y
 | 
 | y
 | 
 | 
 | EN
 | alpha
 | y
 | 
 | 
 | 0
 | always
 | 
 | 0
 | n
 | y
 | 0
 | 1
 | n
 | 
 | n
 | 50
 | n
 | 0
 | y
 | n
 | n
 | 1
 | 25.00
 | 0.00
 | y
 | n
 | n
 | n
 | 120
 | 300
 | y
 | 24
 | 1
 | 468
 | 60
 | y
 | y
 | y
 | 
 | 
 | 
 | y
 | y
 | y
 | y
 | 
 | 
 | 1
 | 1
 | n
 | 
 | y
 | 10
 | 
 | 
 | y
 | 
 | 0
 | 
 | n
 | none
 | 25
 | 
 | 
 | 
 | 
|-
! Extra
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
|}


<!--
Table structure for `webid_statssettings`
-->

{| class="wikitable" style="text-align:center;"
|+'''webid_statssettings'''
|-
! Type
 | enum('y','n')
 | enum('y','n')
 | enum('y','n')
 | enum('y','n')
|-
! Null
 | NO
 | NO
 | NO
 | NO
|-
! Default
 | y
 | y
 | y
 | y
|-
! Extra
 | 
 | 
 | 
 | 
|}


<!--
Table structure for `webid_tax`
-->

{| class="wikitable" style="text-align:center;"
|+'''webid_tax'''
|-
! Type
 | int(2)
 | varchar(30)
 | double(16,2)
 | text
 | text
 | int(1)
|-
! Null
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
|-
! Default
 | 
 | 
 | 
 | 
 | 
 | 0
|-
! Extra
 | auto_increment
 | 
 | 
 | 
 | 
 | 
|}


<!--
Table structure for `webid_useraccounts`
-->

{| class="wikitable" style="text-align:center;"
|+'''webid_useraccounts'''
|-
! Type
 | int(11)
 | int(15)
 | int(15)
 | int(15)
 | double(8,2)
 | double(8,2)
 | double(8,2)
 | double(8,2)
 | double(8,2)
 | double(8,2)
 | double(8,2)
 | double(8,2)
 | double(8,2)
 | double(8,2)
 | double(8,2)
 | double(8,2)
 | double(8,2)
 | double(8,2)
 | double(8,2)
 | int(1)
|-
! Null
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
|-
! Default
 | 
 | 0
 | 0
 | 0
 | 0.00
 | 0.00
 | 0.00
 | 0.00
 | 0.00
 | 0.00
 | 0.00
 | 0.00
 | 0.00
 | 0.00
 | 0.00
 | 0.00
 | 0.00
 | 0.00
 | 
 | 0
|-
! Extra
 | auto_increment
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
|}


<!--
Table structure for `webid_users`
-->

{| class="wikitable" style="text-align:center;"
|+'''webid_users'''
|-
! Type
 | int(32)
 | varchar(20)
 | varchar(60)
 | varchar(5)
 | tinytext
 | tinytext
 | varchar(25)
 | varchar(20)
 | varchar(30)
 | varchar(10)
 | varchar(40)
 | varchar(50)
 | int(15)
 | int(11)
 | int(11)
 | int(8)
 | int(1)
 | int(1)
 | double(16,2)
 | text
 | text
 | enum('one','cum','none')
 | enum('yes','no')
 | enum('html','text')
 | datetime
 | text
 | text
 | enum('y','n')
 | int(3)
 | varchar(50)
 | varchar(50)
 | varchar(50)
 | varchar(50)
 | varchar(50)
 | varchar(50)
 | char(2)
|-
! Null
 | NO
 | NO
 | NO
 | YES
 | YES
 | YES
 | YES
 | YES
 | YES
 | YES
 | YES
 | YES
 | YES
 | NO
 | NO
 | YES
 | YES
 | NO
 | NO
 | YES
 | YES
 | NO
 | NO
 | NO
 | NO
 | YES
 | YES
 | NO
 | NO
 | YES
 | YES
 | YES
 | YES
 | YES
 | YES
 | NO
|-
! Default
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 0
 | 0
 | 0
 | 0
 | 0
 | 0.00
 | 
 | 
 | one
 | yes
 | html
 | 0000-00-00 00:00:00
 | 
 | 
 | y
 | 0
 | 
 | 
 | 
 | 
 | 
 | 
 | 
|-
! Extra
 | auto_increment
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
|}


<!--
Table structure for `webid_usersips`
-->

{| class="wikitable" style="text-align:center;"
|+'''webid_usersips'''
|-
! Type
 | int(11)
 | int(32)
 | varchar(15)
 | enum('first','after')
 | enum('accept','deny')
|-
! Null
 | NO
 | YES
 | YES
 | NO
 | NO
|-
! Default
 | 
 | 
 | 
 | first
 | accept
|-
! Extra
 | auto_increment
 | 
 | 
 | 
 | 
|}


<!--
Table structure for `webid_winners`
-->

{| class="wikitable" style="text-align:center;"
|+'''webid_winners'''
|-
! Type
 | int(11)
 | int(32)
 | int(32)
 | int(32)
 | double(16,2)
 | int(15)
 | tinyint(1)
 | tinyint(1)
 | int(11)
 | int(1)
 | int(1)
 | int(1)
 | int(1)
|-
! Null
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
 | NO
|-
! Default
 | 
 | 0
 | 0
 | 0
 | 0.00
 | 0
 | 0
 | 0
 | 1
 | 0
 | 0
 | 1
 | 0
|-
! Extra
 | auto_increment
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
 | 
|}

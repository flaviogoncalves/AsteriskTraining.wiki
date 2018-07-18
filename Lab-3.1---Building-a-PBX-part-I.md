This labs are part of the training Complete Asterisk Training at www.udemy.com, attend using our [discounted coupon](
https://www.udemy.com/building-a-complete-pbx-with-asterisk/?couponCode=GITHUB2018)

SIP Extensions and trunks configuration 

> Note: I have made two modifications in the script since the video. I have changed from bindaddr to udpbindaddr. In the peer channel I have changed from secret to remotesecret. In later versions, this options have changed, the old options still works (the lab worked just fine), but this seem to be the most correct configuration. 

Step 0: Remove chan_pjsip to avoide conflicts

`cd /etc/asterisk`\
`vi modules.conf`

Step 1: Move the sample file to sip.conf.default

`cd /etc/asterisk `\
`mv sip.conf sip.conf.default`

Step 2: Configure the general options in the file /etc/asterisk/sip.conf

Use your favorite editor to include the following lines in the beggining of the file

`[general]`\
`udpbindaddr = 0.0.0.0:5060`\
`context = dummy`\
`disallow = all`\
`allow = ulaw`\
`alwaysauthreject=yes`\
`allowguest=no`

Step 3: Configure your SIP extensions 

`[zoiper]`\
`type=friend`\
`secret=#supersecret#`\
`host=dynamic`\
`qualify=yes`\
`directmedia=no`\
`context=from-internal`

`[xlite]`\
`type=friend`\
`secret=#supersecret#`\
`host=dynamic`\
`qualify=yes`\
`directmedia=no`\
`context=from-internal`

Step 4: Configure your softphones as explained in the corresponding lecture
 
Step 5: Configure your SIP trunk 

Edit /etc/asterisk/sip.conf using your favorite editor

At the end of the general section include the following lines.
 
`[general]`\
`register=>1010:supersecret@sip.api4com.com:5600/9999`

`[siptrunk]`\
`type=peer`\
`defaultuser=1010`\
`remotesecret=supersecret`\
`port=5600`\
`insecure=invite`\
`host=sip.api4com.com`\
`fromuser=1010`\
`fromdomain=sip.api4com.com`\
`context=from-siptrunk`

Step 5: Check the creation of the extensions and trunks using 

`sip reload`\
`sip show peers`\
`sip show registry`

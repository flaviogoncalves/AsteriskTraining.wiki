Configuring extensions and sip trunks

Step  0: Remove chan_pjsip to avoid conflicts

`cd /etc/asterisk`\
`vi modules.conf`

Step 1: Move the samples file to sip.conf.default

`cd /etc/asterisk `\
`mv sip.conf sip.conf.default`

Step 2: Configure the general options in the file  /etc/asterisk/sip.conf

Use your favourite editor to include the following lines in the beggining of the file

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

Step 4: Confogure your softphones as explained in the corresponding presentation
 
Step 5: Configure your SIP trunk 

Edit /etc/asterisk/sip.conf using vi or nano

In the bottom of the general section include the following lines
 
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

Step 5: Verify the creation of extensions and trunks using 

`sip show registry`

Lab 5 - SIP using the new channel driver PJSIP. 

Step 1 - Disable chan_sip and load chan_pjsip

Edit /etc/asterisk/modules.conf and change the following lines. 

`;noload => chan_pjsip.so`\
`noload =>chan_sip.so`

Step 2 - Save the original pjsip.conf

Step 3 - Configure the new pjsip.conf

`[transport-udp-main]`\
`type=transport`\
`protocol=udp`\
`bind=0.0.0.0:5060`\
`[transport-udp-alternative]`\
`type=transport`\
`protocol=udp`\
`bind=0.0.0.0:5080`

`[xlite]`\
`type=endpoint`\
`transport=transport-udp-main`\
`context=from-internal`\
`disallow=all`\
`allow=ulaw`\
`aors=xlite`\
`auth=xlite`\
`[xlite]`\
`type=auth`\
`auth_type=userpass`\
`username=xlite`\
`password=#supersecret#`\
`[xlite]`\
`type=aor`\
`max_contacts=2`

`[zoiper]`\
`type=endpoint`\
`transport=transport-udp-main`\
`context=from-internal`\
`disallow=all`\
`allow=ulaw`\
`aors=zoiper`\
`auth=zoiper`\
`[zoiper]`\
`type=auth`\
`auth_type=userpass`\
`username=zoiper`\
`password=#supersecret#`
`[zoiper]`\
`type=aor`\
`max_contacts=2`

`[blink]`\
`type=endpoint`\
`transport=transport-udp-main`\
`context=from-internal`\
`disallow=all`\
`allow=ulaw`\
`aors=blink`\
`auth=blink`
`[blink]`\
`type=auth`\
`auth_type=userpass`\
`username=blink`\
`password=#supersecret#`\
`[blink]`\
`type=aor`\
`max_contacts=2`

Step 7 - Change the naming of the SIP channels in extensions.conf

`exten=>6000,1,macro(stdexten,PJSIP/zoiper)`\
`exten=>6001,1,macro(stdexten,PJSIP/xlite)`\
`exten=>6002,1,macro(stdexten,PJSIP/blink)`\
`exten=>6003,1,macro(stdexten,PJSIP/bria)`

`exten=>1,1,dial(SIP/zoiper)`\
`exten=>2,1,dial(SIP/xlite)`\
`exten=>3,1,dial(SIP/bria)`\
`exten=>6000,1,Dial(SIP/zoiper)`\
`exten=>6001,1,Dial(SIP/xlite)`

Step 8 - Test calls between extensions, please reload all phones. Pay attention to disable stun on all phones

Step 9 - Create the registration object

Edit the file /etc/asterisk/pjsip.conf

exten=>_9.,1,dial(PJSIP/${EXTEN:1}@siptrunk,20)

Step 10 - Create the SIP trunk

Step 11 - Change the naming of the SIP channels in extensions.conf

Step 12 - Test the outgoing calls

Step 13 - Test the incoming calls


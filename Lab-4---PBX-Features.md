Lab Preparation:

Before doing this lab add another extensions 6002, install a Blink softphone as an additional extension. In all Dial commands add the options 'tT' to enable transfers.

1 - Music On Hold

To test music on hold type commands below

Edit the file /etc/asterisk/extensions.conf and add the following configuration in the context [from-internal]

`exten => 8100,1,Answer()`\
`exten => 8100,n,MusicOnHold(default,30)`

> Note: Don't forget to reload the dialplan 

`CLI>dialplan reload`

Test by dialing 8100

2 - Blind Call Transfer 

We will test only the transfer executed by Asterisk. If you have phones supporting transfers by using SIP refer (usually paid phones and softphones), please check the instructions of your phone. 

Change the value of the parameter _featuredigittimeout_ in the file _/etc/asterisk/features.conf_ this variable controls the time between digits. The standard value is 500ms, change it to 2000ms. 

> Note: Use _module reload features_ to reload the features.conf

To test the blind transfer, dial from one softphone to the other, now in the destination type #. You will hear the world "transfer". The dial an external number such as 913052345678 and again #. 

3 - Consultative Call Transfer (Attended Transfer)

In the features.conf remove the remark from the atxfer and change accordingly

`transferdigittimeout => 5`

`[featuremap]`\
`atxfer => *2                   ; Attended transfer`

> Note: Use _module reload features_ to reload the features.conf

Dial from phone A to B, press *2 to transfer to the destination number (Use 9130523456789). After the second call is answered, hangup the phone.  

4 - Call Parking

Prepare your dialplan for call parking

in the file /etc/asterisk/extensions.conf in the context [from-internal] add.

`include => parkedcalls`

> Note: Don't forget to reload the dialplan. 

To test, call from one phone to the other, transfer to the 700, record the parked extensions. hangup the phone and call the parked extension a few seconds later, you should get the same call. 

5 - Call Pickup

Prepare Asterisk for call pickup. 

Edit the file /etc/asterisk/features.conf and remove the semicolon (;) from the following line

`;pickupexten = *8`

> Note: Don't forget to issue features reload to reload the features

> Note: Use _module reload features_ to reload the features.conf

Prepare your extensions for the Call Pickup adding the extensions in callgroups and pickupgroups

callgroup=1
pickupgroup=1
directmedia=no

Note: Don't forget the SIP reload

`CLI> sip reload`

Call from the blink phone to the zoiper and capture from xlite

6 - Follow Me


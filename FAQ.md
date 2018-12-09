Frequently Asked Question

Q: Are the labs working with Asterisk 16. 
A: No, Macro does not work with the newest version, you can replace Macro with Gosub if you want. In the future I will publich new labs for Asterisk 16.

Q: Do you provide remote access and troubleshooting to the Labs. 
A: No, for a low cost training is not viable to expend hours troubleshooting local environments. My only guarantee is the labs free of bugs, if you found and report a bug I will update the instructions as soon as possible. Considering exactly the same environment where they were created and demonstrated. 

Q: Can't register in the remote SIP server. 
A: Please check the port. The port in the remote server is 5600 instead of 5060. I use this port to avoid having logs full of messages of people scanning the server (friendly scanner).

register=>1040:supersecret@sip.api4com.com:5600/9999

Q: I'm seeing the message [Oct 12 06:04:24] WARNING[2697] chan_sip.c: Retransmission timeout reached on transmission 724916584 for seqno 1 (Critical Response) -- See https://wiki.asterisk.org/wiki/display/AST/SIP+Retransmissions. What I should do. 
A: This message indicates a communication problem usually caused by NAT.  The only way to fully discover is to use >sip set debug on in the console and check the addresses to isolate the router causing the problem. 

Q: Cannot disable PJSIP
A: Edit the file modules.conf
noload = chan_pjsip.so
noload = res_pjsip.so
On VI to exit the screen, use :wq
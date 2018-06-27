Music On Hold

1 - To test music on hold type commands below

Edit the file /etc/asterisk/extensions.conf and add the following configuration in the context [from-internal]

`exten => 9100,1,Answer()`\
`exten => 9100,n,MusicOnHold(30)`

Note: Don't forget to reload the dialplan 

`CLI>dialplan reload`

Test by dialing 9100

2. Blind Call Transfer 

We will test only the transfer executed by Asterisk. If you have phones supporting transfers by using SIP refer (usually paid phones and softphones), please check the instructions of your phone. 

Change the value of the parameter _featuredigittimeout_ in the file _/etc/asterisk/features.conf_ this variable controls the time between digits. The standard value is 500ms, change it to 2000ms. 

To test the blind transfer, dial from one softphone to the other, now in the destination type #. You will hear the world "transfer". The dial an external number such as 913052345678 and again #. 

3. Consultative Call Transfer (Attended Transfer)

In the features.conf remove the remark from the atxfer and change accordingly

`transferdigittimeout => 5`

`[featuremap]`\
`atxfer => *2                   ; Attended transfer`

Dial from phone A to B, press *2 to transfer to the destination number (Use 9130523456789). After the second call is answered, hangup the phone.  

4. Call Parking

Prepare o seu plano de discagem para o estacionamento de chamadas:
extensions.conf
include => parkedcalls
OBS.: não se esqueça de digitar dialplan reload na console do Asterisk para ativar as alterações realizadas.
Para testar o estacionamento de chamadas: disque do ramal do softfone para um dos aparelhos do ATA
No telefone ATA transfira a ligação para o número 700. O sistema vai lhe informar o número da sala onde a ligação foi estacionada. Desligue o telefone.
Do outro aparelho ligado ao ATA disque para o número da sala informado no item anterior e veja o que acontece.

5. Call Pickup
Prepare o Asterisk para a captura de chamadas:
Edite o arquivo /etc/asterisk/features.conf e remova o “;” (comentário) da linha abaixo:
;pickupexten = *8
OBS.: Não esqueça de digitar “features reload” na console do Asterisk para ativar as alterações realizadas.
CLI> module reload res_features.so
Prepare seus ramais SIP para a captura de chamadas, Edite o arquivo /etc/asterisk/sip.conf e adicione as linhas abaixo na configuração de todos os usuários:
callgroup=1
pickupgroup=1
directmedia=no
OBS.: não se esqueça de digitar “sip reload” na console do Asterisk para ativar as alterações realizadas.
CLI> sip reload
Peça para alguém dos outros grupos para discar para o seu softfone SIP
Do IP phone disque *8# e capture a ligação.

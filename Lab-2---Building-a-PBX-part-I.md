SIP Extensions and trunks configuration 

Step 1: Move the sample file to sip.conf.default

`cd /etc/asterisk `\
`mv sip.conf sip.conf.default`

Step 2: Configure the general options in the file /etc/asterisk/sip.conf

Use your favorite editor to include the following lines in the beggining of the file

`[general]`\
`bindport = 5060`\
`bindaddr = 0.0.0.0`\
`context = dummy`\
`disallow = all`\
`allow = ulaw`\
`alwaysauthreject=yes`\
`allowguest=no`\

Step 3: Configure your SIP extensions 

`[zoiper]`\
`type=friend`\
`secret=#supersecret#`\
`host=dynamic`\
`qualify=yes`\
`directmedia=no`\
`context=from-internal`\

`[xlite]`\
`type=friend`\
`secret=#supersecret#`\
`host=dynamic`\
`qualify=yes`\
`directmedia=no`\
`context=from-internal`\

Passo 3: Configure seu xlite e pap2 como foi mostrado no vídeo do capítulo.
 
Passo 4: Configure um tronco SIP para uma operadora. 
[general]
bindaddr=10.8.30.57
bindport=5060
context=invalido
allowguest=no
alwaysauthreject=yes
disallow=all
allow=ulaw

register=>1010:supersecret@sip.api4com.com:5600/9999
[troncosip]
type=peer
defaultuser=1010
secret=supersecret
port=5600
insecure=invite
host=sip.api4com.com
fromuser=1010
fromdomain=sip.api4com.com
contexto=from-sip

Insira os dados da conta que foi criada para seu usuário no provedor de serviços VoIP. 
Passo 5: Verifique a criação dos ramais e troncos no Asterisk usando os comandos abaixo:
Reinicie o Asterisk para a carga do SIP. Se o SIP nunca foi configurado é necessário reinicializar. Uma recarga simples do canal SIP usando reload não altera os parâmetros de ligação a endereços e portas. 
sip reload
sip show peers
sip show registry

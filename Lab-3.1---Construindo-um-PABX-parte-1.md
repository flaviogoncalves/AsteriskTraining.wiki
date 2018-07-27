Configuração de extensões e troncos SIP

Passo  0: Remova o chan_pjsip para evitar conflitos

`cd /etc/asterisk`\
`vi modules.conf`

Passo  1: Mova o arquivo de exemplo para sip.conf.default

`cd /etc/asterisk `\
`mv sip.conf sip.conf.default`

Passo 2: Configure as opções gerais no arquivo /etc/asterisk/sip.conf

Use o seu editor favorito para incluir as seguintes linhas no início do arquivo

`[general]`\
`udpbindaddr = 0.0.0.0:5060`\
`context = dummy`\
`disallow = all`\
`allow = ulaw`\
`alwaysauthreject=yes`\
`allowguest=no`

Passo 3: Configure suas extensãoes SIP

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

Passo 4: Configure os seus softphones como explicado na apresentação correspondente
 
Passo 5: Configure o seu tronco SIP 

Edite /etc/asterisk/sip.conf usando seu editor favorito

No fim da seção general inclua as seguintes linhas.
 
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

Passo 5: Verifique a criação dos troncos e extensões usando

`sip show registry`

Downloading and Installing Asterisk (You can check the process in the corresponding lecture) 

In this Lab we will learn how to install Asterisk step by step

Step 1: Install Ubuntu 16.04 (you may use 32 or 64bits), for the examples I have used the 32 bit version

Step 2: Install the dependencies

apt-get install bison openssl libssl-dev libasound2-dev libc6-dev
apt-get install libnewt-dev libncurses5-dev zlib1g-dev gcc g++ make
apt-get install libusb-dev fxload perl

Step 3: Download the source code

cd /usr/src
wget http://downloads.digium.com/pub/asterisk/asterisk-1.15-current.tar.gz

Step 4: Compilar o Asterisk
make
make install
make config
make samples
Passo 7: Teste se o Asterisk carregou sem maiores
problemas usando:
asterisk –vvvvvvvvgc
Passo 8: Pare o processo do Asterisk usando:
cli>stop now
Passo 9: Para iniciar o Asterisk em Background, use:
asterisk
Passo 10: Para se conectar à console do Asterisk executando em Background
asterisk -r
Solucionando Problemas
Os problemas mais comuns da instalação do Asterisk estão na instalação incorreta das
dependências, seguidos de erros de sintaxe nos comandos. Se sua compilação não está
funcionando corretamente verifique:
©2009 Virtual Office Com. e Ind. Ltda. Todos os direitos reservados. Página 3
1. Se todas as dependências estão instaladas. Use o comando apt-get install uma por
uma até achar a que havia sido esquecida.
2. No comando apt-get install linux-headers-`uname –r` são crases e não aspas simples os
caracteres delimitadores.
3. Se o Kernel do CD for diferente do repositório use apt-get upgrade antes de instalar
os headers do Linux.
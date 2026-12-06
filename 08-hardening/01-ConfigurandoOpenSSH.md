**Autor:** `Robson Vaamonde`<br>
**Procedimentos em TI:** http://procedimentosemti.com.br<br>
**Bora para Prática:** http://boraparapratica.com.br<br>
**Robson Vaamonde:** http://vaamonde.com.br<br>
**Facebook Procedimentos em TI:** https://www.facebook.com/ProcedimentosEmTi<br>
**Facebook Bora para Prática:** https://www.facebook.com/BoraParaPratica<br>
**Instagram Procedimentos em TI:** https://www.instagram.com/procedimentoem<br>
**YouTUBE Bora Para Prática:** https://www.youtube.com/boraparapratica<br>
**LinkedIn Robson Vaamonde:** https://www.linkedin.com/in/robson-vaamonde-0b029028/<br>
**Github Robson Vaamonde:** https://github.com/vaamonde<br>

**Data de criação:** `29/09/2026`<br>
**Data de atualização:** `06/12/2026`<br>
**Versão:** `0.03`<br>

> __`Testado e homologado no GNU/Linux Ubuntu Server 26.04.x LTS`__

---

> **OBSERVAÇÃO IMPORTANTE:** COMENTAR NO VÍDEO DE CONFIGURAÇÃO DO OPENSSH A SEGUINTE FRASE: *Configuração do OpenSSH On-Premises realizado com sucesso!!! Então #BoraParaPrática que #VavaAprova*
>
> COMPARTILHAR O SELO DO DESAFIO NAS SUAS REDES SOCIAIS DO LINKEDIN: `@Robson Vaamonde` E NO INSTAGRAM: `@procedimentoem` MARCANDO COM AS HASHTAGS ABAIXO E COPIANDO O CONTEÚDO ESTUDADO DESSA INSTALAÇÃO: 
>
> #boraparapratica #boraparaprática #vaamonde #robsonvaamonde #vavaaprova #ubuntu #ubuntuserver #ubuntuserver2604 #openssh #opensshubuntu #opensshuntuserver #opensshuntuserver2604
>
> LINK DO SELO: https://github.com/vaamonde/ubuntu-2604/blob/main/selos/19-openssh.png

---

Release Ubuntu Server 26.04: https://documentation.ubuntu.com/release-notes/26.04/<br>
Releases All Ubuntu Server: https://wiki.ubuntu.com/Releases<br>
Ciclo de Lançamento do Ubuntu Server: https://ubuntu.com/about/release-cycle<br>
Ubuntu Advantage for Infrastructure: https://ubuntu.com/advantage<br>
Site Oficial do OpenSSH: https://www.openssh.com/<br>
Site Oficial do OpenSSL: https://www.openssl.org/<br>
Site Oficial do PuTTY: https://www.putty.org/<br>

**Conteúdo estudado nessa configuração:**<br>
[#00_ Principais arquivos de configuração desse procedimento no Ubuntu Server](#00_-principais-arquivos-de-configuração-desse-procedimento-no-ubuntu-server)<br>
[#01_ Verificando o Serviço e Versão do OpenSSH Server e Client no Ubuntu Server](#01_-verificando-o-serviço-e-versão-do-openssh-server-e-client-no-ubuntu-server)<br>
[#02_ Verificando a Porta de Conexão do OpenSSH Server no Ubuntu Server](#02_-verificando-a-porta-de-conexão-do-openssh-server-no-ubuntu-server)<br>
[#03_ Atualizando os arquivos de configuração do OpenSSH Server e do Banner no Ubuntu Server](#03_-atualizando-os-arquivos-de-configuração-do-openssh-server-e-do-banner-no-ubuntu-server)<br>
[#04_ Editando os arquivos de configuração do OpenSSH Server e do Banner no Ubuntu Server](#04_-editando-os-arquivos-de-configuração-do-openssh-server-e-do-banner-no-ubuntu-server)<br>
[#05_ Acessando remotamente o OpenSSH Server via Powershell, PuTTY e Git Bash](#05_-acessando-remotamente-o-openssh-server-via-powershell-putty-e-git-bash)<br>
[#06_ Criando um usuário Administrador no Ubuntu Server](#06_-criando-um-usuário-administrador-no-ubuntu-server)<br>
[#07_ Adicionando o usuário Admin no grupo SUDO (Super User Do) do Ubuntu Server](#07_-adicionando-o-usuário-admin-no-grupo-sudo-super-user-do-do-ubuntu-server)<br>
[#08_ Se logando no Terminal TTY (Teletype Bash/Shell) do Ubuntu Server](#08_-se-logando-no-terminal-tty-teletype-bashshell-do-ubuntu-server)<br>
[#09_ Permitindo o Usuário e Grupo Admin Acessar via OpenSSH Server o Ubuntu Server](#09_-permitindo-o-usuário-e-grupo-admin-acessar-via-openssh-server-o-ubuntu-server)<br>
[#10_ Acessando remotamente o OpenSSH Server via Powershell, PuTTY e Git Bash](#10_-acessando-remotamente-o-openssh-server-via-powershell-putty-e-git-bash)<br>
[#11_ Analisando os arquivos de Logs do OpenSSH Server no Ubuntu Server](#11_-analisando-os-arquivos-de-logs-do-openssh-server-no-ubuntu-server)<br>

| **🔐 Tecnologia** | **📖 O que é?** | **🎯 Para que serve?** |
| :---------------- | :-------------- | :--------------------- |
| 🔐 **OpenSSH** | Conjunto de ferramentas de código aberto que implementa o protocolo SSH (Secure Shell). | Permitir conexões remotas seguras, administração de servidores e transferência protegida de arquivos pela rede. |
| 🖥️ **OpenSSH Server (sshd)** | Serviço responsável por receber e administrar conexões SSH no servidor. | Permitir que usuários autorizados acessem remotamente o Ubuntu Server e executem comandos administrativos. |
| 💻 **OpenSSH Client (ssh)** | Aplicativo utilizado para iniciar conexões SSH com outros equipamentos. | Conectar-se remotamente a servidores Linux e outros dispositivos que disponibilizam o serviço SSH. |
| 🛡️ **Segurança de Acesso SSH** | Conjunto de práticas e configurações utilizadas para proteger o serviço SSH. | Reduzir acessos não autorizados por meio de autenticação por chave, restrição de usuários, desativação de métodos inseguros e controle de tentativas de acesso. |
| 📄 **/etc/issue.net** | Arquivo que pode armazenar o texto apresentado pelo banner do SSH. | Fornecer a mensagem exibida antes da autenticação quando configurado por meio da diretiva `Banner` no `sshd_config`. |
| 📄 **/etc/issue** | Arquivo que contém a mensagem apresentada nos terminais locais antes do login. | Exibir avisos e informações de identificação para usuários que acessam o servidor diretamente pelo terminal. |
---

[![OpenSSH Server](http://img.youtube.com/vi//0.jpg)]( "OpenSSH Server")

Link da vídeo aula: 

## 00_ Principais arquivos de configuração desse procedimento no Ubuntu Server

| **📁 Diretório/Arquivo** | **📖 Descrição** |
| :----------------------- | :--------------- |
| 🔐 `/etc/ssh/` | Diretório que armazena os arquivos de configuração do OpenSSH, incluindo configurações do servidor SSH, do cliente SSH e chaves de identificação do servidor. |
| 🖥️ `/etc/ssh/sshd_config` | Arquivo principal de configuração do serviço servidor SSH (*OpenSSH Daemon*). Define opções como porta de conexão, autenticação por senha ou chave pública, acesso do usuário root e limites de tentativas de autenticação. |
| 💻 `/etc/ssh/ssh_config` | Arquivo global de configuração do cliente SSH. Define opções utilizadas quando o servidor inicia conexões SSH para outros equipamentos, como usuário padrão, porta, autenticação e parâmetros de conexão. |
| 📢 `/etc/issue.net` | Arquivo que pode apresentar uma mensagem de identificação ou aviso antes da autenticação em conexões remotas, quando configurado no SSH por meio da diretiva `Banner`. |
| 📢 `/etc/issue` | Arquivo que contém a mensagem exibida nos terminais locais antes do processo de login. Pode apresentar informações institucionais, avisos de segurança e identificação do sistema operacional. |
| 📂 `/var/log/` | Diretório utilizado pelo GNU/Linux para armazenar arquivos de registro (*logs*) de serviços, aplicações e componentes do sistema. |
| 📝 `/var/log/syslog` | Arquivo de log geral do sistema, quando utilizado pelo serviço de registro correspondente. Pode conter mensagens do SSH, inicialização de serviços e outros eventos do Ubuntu. |
| 🔑 `/var/log/auth.log` | Arquivo de log relacionado à autenticação e autorização de usuários. Pode registrar tentativas de conexão SSH, logins bem-sucedidos, falhas de autenticação, uso de `sudo` e outras atividades de segurança. |
| ⚙️ `/var/run/sshd/` | Diretório de execução utilizado pelo serviço SSH para armazenar arquivos temporários necessários ao funcionamento do daemon. Em sistemas atuais, `/var/run` normalmente é um link simbólico para `/run`, cujo conteúdo é temporário e geralmente recriado durante a inicialização do sistema. |
---

## 01_ Verificando o Serviço e Versão do OpenSSH Server e Client no Ubuntu Server
```bash
#verificando o serviço do OpenSSH Server no Ubuntu Server
#opções do comando systemctl: status (runtime status information), restart (Stop and then start
#one or more units), stop (Stop (deactivate) one or more units), start (Start (activate) one or
#more units)
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/systemctl.1.html
sudo systemctl status ssh
sudo systemctl restart ssh
sudo systemctl stop ssh
sudo systemctl start ssh
```
```bash
#analisando os Log's e mensagens de erro do Servidor do OpenSSH no Ubuntu Server
#opção do comando journalctl: -x (catalog), -e (pager-end), -u (unit)
#mais informações acesse a documentação oficial em: https://www.man7.org/linux/man-pages/man1/journalctl.1.html
sudo journalctl -xeu ssh
```

> **OBSERVAÇÃO IMPORTANTE:** Por que sempre é necessário verificar a versão do serviço de rede que você está implementando ou configurando no Servidor Ubuntu Server, devido as famosas falhas de segurança chamadas de: *CVE (Common Vulnerabilities and Exposures)*, com base na versão utilizada podemos pesquisar no site do **Ubuntu Security CVE Reports:** https://ubuntu.com/security/cves as falhas de segurança encontradas e corrigidas da versão do nosso aplicativo, o que ela afeta, se foi corrigida e como aplicar a correção.

```bash
#verificando as versões do OpenSSH Server no Ubuntu Server
#opção do comando sshd e sshd: -V (version)
#mais informações acesse a documentação oficial em: https://linux.die.net/man/8/sshd
sudo sshd -V
```
```bash
#verificando as versões do OpenSSH Client no Ubuntu Server
#opção do comando ssh: -V (version)
#mais informações acesse a documentação oficial em: https://linux.die.net/man/1/ssh
sudo ssh -V
```

## 02_ Verificando a Porta de Conexão do OpenSSH Server no Ubuntu Server
```bash
#verificando a porta padrão TCP-22 do OpenSSH Server no Ubuntu Server
#opção do comando lsof: -n (network number), -P (port number), -i (list IP Address), -s (alone directs)
#mais informações acesse a documentação oficial em: https://linux.die.net/man/8/lsof
sudo lsof -nP -iTCP:'22' -sTCP:LISTEN
```

## 03_ Atualizando os arquivos de configuração do OpenSSH Server e do Banner no Ubuntu Server
```bash
#fazendo o backup do arquivo de configuração do OpenSSH Server no Ubuntu Server
#opção do comando cp: -v (verbose)
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/cp.1.html
sudo cp -v /etc/ssh/sshd_config /etc/ssh/sshd_config.old
```
```bash
#atualizando o arquivo de configuração do OpenSSH Server do Ubuntu Server do Github
#opção do comando wget: -v (verbose), -O (output file)
#mais informações acesse a documentação oficial em: https://linux.die.net/man/1/wget
sudo wget -v -O /etc/ssh/sshd_config https://raw.githubusercontent.com/vaamonde/ubuntu-2604/main/conf/sshd_config
```
```bash
#atualizando o arquivo de configuração do Banner do Ubuntu Server do Github
#opção do comando wget: -v (verbose), -O (output file)
#mais informações acesse a documentação oficial em: https://linux.die.net/man/1/wget
sudo wget -v -O /etc/issue.net https://raw.githubusercontent.com/vaamonde/ubuntu-2604/main/conf/issue.net
```
```bash
#atualizando o arquivo de configuração do Prompt de Login do Ubuntu Server do Github
#opção do comando wget: -v (verbose), -O (output file)
#mais informações acesse a documentação oficial em: https://linux.die.net/man/1/wget
sudo wget -v -O /etc/issue https://raw.githubusercontent.com/vaamonde/ubuntu-2604/main/conf/issue
```

## 04_ Editando os arquivos de configuração do OpenSSH Server e do Banner no Ubuntu Server
```bash
#editando o arquivo de configuração do OpenSSH Server no Ubuntu Server
#mais informações veja a documentação oficial em: https://linux.die.net/man/5/sshd_config
#mais informações acesse a documentação oficial em: https://linux.die.net/man/1/vi
sudo vim /etc/ssh/sshd_config
```
```bash
#habilitando o número de linhas do arquivo sshd_config
ESC SHIFT :set number <Enter>
```
```bash
#entrando no modo de edição do editor de texto VIM
INSERT
```
```bash
#alterar as variáveies ListenAddress nas linhas: 25 até 26
#ListenAddress 172.16.1.xxx para: SEU_ENDEREÇO_IPV4_DO_UBUNTU
#OBSERVAÇÃO: ALTERAR O ENDEREÇO IPv4 CONFORME A SUA NECESSIDADE
ListenAddress SEU_ENDEREÇO_IPV4_DO_UBUNTU
ListenAddress SEU_ENDEREÇO_IPV6_DO_UBUNTU

#alterar a variável AllowUsers na linha: 117
#OBSERVAÇÃO: ALTERAR O USUÁRIO DE ACESSO CONFORME A SUA NECESSIDADE
AllowUsers SEU_USUÁRIO

#alterar a variável AllowGroups na linha: 124
#OBSERVAÇÃO: ALTERAR O GRUPO DE ACESSO CONFORME A SUA NECESSIDADE
AllowGroups SEU_GRUPO_DO_USUÁRIO
```
```bash
#salvar e sair do arquivo
ESC SHIFT :x <Enter>
```
```bash
#testando o arquivo de configuração do OpenSSH Server no Ubuntu Server
#opção do comando sshd: -T (text mode check configuration)
sudo sshd -T
```
```bash
#editando o arquivo de configuração do Banner do Ubuntu Server
#mais informações veja a documentação oficial em: https://linux.die.net/man/5/issue.net
#mais informações acesse a documentação oficial em: https://linux.die.net/man/1/vi
sudo vim /etc/issue.net
```
```bash
#entrando no modo de edição do editor de texto VIM
INSERT
```
```bash
#alterar a linha 5: Servidor e Admin
#OBSERVAÇÃO: ALTERAR O BANNER CONFORME A SUA NECESSIDADE
Servidor: wsseunome - Admin: SEU NOME E SOBRENOME
```
```bash
#salvar e sair do arquivo
ESC SHIFT :x <Enter>
```
```bash
#editando o arquivo de configuração do Prompt de Login do Ubuntu Server
#mais informações veja a documentação oficial em: https://linux.die.net/man/5/issue
#mais informações acesse a documentação oficial em: https://linux.die.net/man/1/vi
sudo vim /etc/issue
```
```bash
#entrando no modo de edição do editor de texto VIM
INSERT
```
```bash
#alterar a linha 1: Servidor do Projeto
#OBSERVAÇÃO: ALTERAR O PROMPT CONFORME A SUA NECESSIDADE
Servidor do Projeto NOME_DO_SEU_PROJETO - GNU/Linux Server

#alterar a linha 4: Administrador do servidor
#OBSERVAÇÃO: ALTERAR O PROMPT CONFORME A SUA NECESSIDADE
Administrador do servidor.: SEU_NOME_E_SOBRENOME 
```
```bash
#salvar e sair do arquivo
ESC SHIFT :x <Enter>
```
```bash
#reiniciar e verificar o status do serviço do OpenSSH Server no Ubuntu Server
#opções do comando systemctl: status (runtime status information), restart (Stop and then 
#start one or more units)
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/systemctl.1.html
sudo systemctl restart ssh
sudo systemctl status ssh
```
```bash
#analisando os Log's e mensagens de erro do Servidor do OpenSSH no Ubuntu Server
#opção do comando journalctl: -t (identifier), x (catalog), e (pager-end), u (unit)
#mais informações acesse a documentação oficial em: https://www.man7.org/linux/man-pages/man1/journalctl.1.html
sudo journalctl -t sshd
sudo journalctl -xeu ssh
```

## 05_ Acessando remotamente o OpenSSH Server via Powershell, PuTTY e Git Bash
```bash
#acessando o OpenSSH via Powershell
Windows
  Pesquisa do Windows
    Powershell
      ssh seu_usuário@ENDEREÇO_IPV4_SERVIDOR (alterar para o endereço IPv4 do seu servidor)
```
```bash
#acessando o OpenSSH via PuTTY
Windows
  Pesquisa do Windows
    PuTTY

Category
  Session
    Host Name (or IP address): seu_usuário@ENDEREÇO_IPV4_SERVIDOR (alterar para o endereço IPv4 do seu servidor)
    Port: 22
    SSH: On
<Open>
```
```bash
#acessando o OpenSSH via Git Bash no Windows
Windows
  Git Bash
    ssh seu_usuário@ENDEREÇO_IPV4_SERVIDOR (alterar o usuário e endereço IPv4 do seu servidor)
```
```bash
#acessando o OpenSSH via Terminal no Linux Mint
Linux
  Terminal: Ctrl + Alt + T
    ssh seu_usuário@ENDEREÇO_IPV4_SERVIDOR (alterar o usuário e endereço IPv4 do seu servidor)
```
```bash
#verificando informações detalhadas dos usuários logados no Ubuntu Server
#mais informações veja a documentação oficial em: https://man7.org/linux/man-pages/man1/w.1.html
sudo w
```

Entendendo a saída do comando: __`w`__<br>
| **Campo** | **Valor** | **Descrição** |
| :-------- | :-------- | :------------ |
| 🕒 **Current Time** | `12:22:16` | Hora em que o comando `w` foi executado. |
| ⏱️ **System Uptime** | `14 min` | Tempo decorrido desde a inicialização do servidor. |
| 👥 **Logged-in Users** | `2 users` | Quantidade de usuários atualmente conectados ao sistema. |
| 📊 **Load Average (1 min)** | `1,23` | Carga média absoluta do sistema nos últimos 1 minuto em relação ao vCPU. |
| 📊 **Load Average (5 min)** | `1,62` | Carga média absoluta do sistema nos últimos 5 minutos em relação ao vCPU. |
| 📊 **Load Average (15 min)** | `1,10` | Carga média absoluta do sistema nos últimos 15 minutos em relação ao vCPU. |
| 👤 **USER** | `vaamonde` | Usuário atualmente conectado à sessão. |
| 🖥️ **TTY** | `pts/0` | Terminal virtual utilizado pela sessão SSH ou terminal remoto. |
| 🌐 **FROM** | `172.16.1.113` | Endereço IP de origem da conexão do usuário. |
| 🕐 **LOGIN@** | `12:21` | Horário em que o usuário iniciou a sessão. |
| ⏸️ **IDLE** | `0.00s` | Tempo desde a última atividade no terminal. |
| ⚙️ **JCPU** | `0.09s` | Tempo de CPU utilizado por todos os processos associados à sessão. |
| ⚙️ **PCPU** | `0.04s` | Tempo de CPU utilizado pelo processo atualmente em execução. |
| 💻 **WHAT** | `w` | Comando/processo atualmente executado pelo usuário. |
| 🖥️ **TTY** | `tty1` | Terminal físico/virtual local utilizado pela segunda sessão. |
| 🏠 **FROM** | `-` | Indica que a sessão é local e não possui endereço IP remoto. |
| 🕐 **LOGIN@** | `12:21` | Horário em que a segunda sessão foi iniciada. |
| ⏸️ **IDLE** | `1:18` | Tempo decorrido desde a última atividade nessa sessão. |
| ⚙️ **JCPU** | `0.15s` | Tempo de CPU utilizado pelos processos associados à sessão. |
| ⚙️ **PCPU** | `0.15s` | Tempo de CPU utilizado pelo processo atualmente associado à sessão. |
| 💻 **WHAT** | `-bash` | Shell Bash em execução na sessão local. |
---

```bash
#verificando os usuários logados remotamente no Ubuntu Server
#opção do comando loginctl: -a (all)
#mais informações veja a documentação oficial em: https://man7.org/linux/man-pages/man1/who.1.html
sudo loginctl -a
```

Entendendo a saída do comando: __`loginctl -a`__<br>
| **Campo** | **Valor** | **Descrição** |
| :--- | :--- | :--- |
| 🆔 **SESSION** | `16`, `17`, `72` | Identificador único da sessão de login registrada pelo systemd-logind. |
| 👤 **UID** | `1000` | Identificador numérico (User ID) do usuário associado à sessão. |
| 🙍 **USER** | `vaamonde` | Nome da conta de usuário responsável pela sessão. |
| 🖥️ **SEAT** | `-` | Identificação do dispositivo físico de acesso. O sinal `-` indica que não existe um Seat associado. |
| ⚙️ **LEADER** | `3270`, `3279`, `6362` | PID (Process ID) do processo líder associado à sessão. |
| 🏷️ **CLASS** | `user`, `manager` | Classificação da sessão. `user` representa uma sessão de usuário e `manager` uma sessão associada ao gerenciador de usuário do systemd. |
| ⌨️ **TTY** | `-` | Terminal (TeleTYpewriter) associado à sessão. O sinal `-` indica que não existe um TTY específico registrado. |
| 💤 **IDLE** | `no` | Indica se a sessão está ociosa. `no` significa que não está marcada como ociosa. |
| 🕒 **SINCE** | `-` | Data e hora desde quando a sessão está ociosa. O sinal `-` indica que não existe horário registrado. |
| 📊 **SESSIONS LISTED** | `3 sessions listed.` | Informa que foram encontradas três sessões registradas pelo systemd-logind. |
---

## 06_ Criando um usuário Administrador no Ubuntu Server

> **OBSERVAÇÃO IMPORTANTE:** NESSE EXEMPLO ESTÁ SENDO CRIADO UM USUÁRIO ADMIN PARA A ADMINISTRAÇÃO DO SERVIDOR, *NÃO RECOMENDO CRIAR UM USUÁRIO CHAMADO:* __`admin`__ POIS É UM USUÁRIO CONHECIDO E EXISTE VÁRIOS SOFTWARE DE **FORÇA BRUTA (BRUTE FORCE)** QUE USA ESSE USUÁRIO PARA *INVADIR SERVIDORES*. NESSE EXEMPLO SERÁ CRIADO APENAS PARA EFEITO DE APRENDIZAGEM.
>
> **OBSERVAÇÃO** Mais informações veja o Site do Wikipedia das 10.000 senhas mais comuns: https://en.wikipedia.org/wiki/Wikipedia:10,000_most_common_passwords

```bash
#criando o usuário Admin local no Ubuntu Server
#OBSERVAÇÃO: ALTERAR A SENHA DO USUÁRIO ADMIN CONFORME SUA NECESSIDADE
#mais informações veja a documentação oficial em: https://linux.die.net/man/8/adduser
sudo adduser admin
  New password: sua_senha
  Retype new password: sua_senha
    Full Name []: Admin Sua Empresa
    Room Number []: <Enter>
    Work Phone []: <Enter>
    Home Phone []: <Enter>
    Other []: <Enter>
  Is the information correct? [Y/n] y <Enter>
```
```bash
#listando o usuário criado no arquivo passwd no Ubuntu Server
#opção do comando cat: -n (number line)
#opção do redirecionador |: Conecta a saída padrão com a entrada padrão de outro comando
#mais informações veja a documentação oficial em: https://man7.org/linux/man-pages/man1/cat.1.html
#mais informações veja a documentação oficial em: https://man7.org/linux/man-pages/man1/grep.1.html
sudo cat -n /etc/passwd | grep admin
```
```bash
#listando o usuário criado com o comando getent (MAIS SIMPLES) no Ubuntu Server
#opção do comando getent: passwd (the database system user)
#mais informações veja a documentação oficial em: https://man7.org/linux/man-pages/man1/getent.1.html
sudo getent passwd admin
```
```bash
#listando o grupo criado no arquivo group no Ubuntu Server
#opção do comando cat: -n (number line)
#opção do redirecionador |: Conecta a saída padrão com a entrada padrão de outro comando
#mais informações veja a documentação oficial em: https://man7.org/linux/man-pages/man1/cat.1.html
#mais informações veja a documentação oficial em: https://man7.org/linux/man-pages/man1/grep.1.html
sudo cat -n /etc/group | grep admin
```
```bash
#listando o grupo criado com o comando getent (MAIS SIMPLES) no Ubuntu Server
#opção do comando getent: group (the database system group)
#mais informações veja a documentação oficial em: https://man7.org/linux/man-pages/man1/getent.1.html
sudo getent group admin
```

## 07_ Adicionando o usuário Admin no grupo SUDO (Super User Do) do Ubuntu Server
```bash
#adicionando o usuário Admin ao grupo do SUDO no Ubuntu Server
#opção do comando usermod: -a (append), -G (groups)
#mais informações veja a documentação oficial em: https://man7.org/linux/man-pages/man8/usermod.8.html
sudo usermod -a -G sudo admin
```
```bash
#verificando os grupos do usuário Admin no Ubuntu Server
#mais informações veja a documentação oficial em: https://man7.org/linux/man-pages/man1/groups.1.html
sudo groups admin
```
```bash
#verificando as identificações de grupos do usuário Admin no Ubuntu Server
#mais informações veja a documentação oficial em: https://man7.org/linux/man-pages/man1/id.1.html
sudo id admin
```
```bash
#verificando as informações do grupo SUDO no Ubuntu Server
#opção do comando getent: group (the database system group)
#mais informações veja a documentação oficial em: https://man7.org/linux/man-pages/man1/getent.1.html
sudo getent group sudo
```

## 08_ Se logando no Terminal TTY (Teletype Bash/Shell) do Ubuntu Server
```bash
#abrindo um segundo Terminal TTY (Teletype) no Ubuntu Server
Atalho: Alt + F2

Ubuntu 26.04.11 LTS srvseunome tty2
  wsseunome login: admin
  Password: sua_senha

#para sair do Terminal TTY você pode digitar os comandos
logout   #(sair do login)
exit     #(sair do login)
Ctrl+D   #(atalho para sair do login)

#voltar para o primeiro Terminal TTY (Teletype) do Ubuntu Server
Atalho: Alt + F1
```

## 09_ Permitindo o Usuário e Grupo Admin Acessar via OpenSSH Server o Ubuntu Server
```bash
#editando o arquivo de configuração do OpenSSH Server no Ubuntu Server
#mais informações veja a documentação oficial em: https://linux.die.net/man/5/sshd_config
#mais informações acesse a documentação oficial em: https://linux.die.net/man/1/vi
sudo vim /etc/ssh/sshd_config
```
```bash
#habilitando o número de linhas do arquivo sshd_config
ESC SHIFT :set number <Enter>
```
```bash
#entrando no modo de edição do editor de texto VIM
INSERT
```
```bash
#adicionando o usuário Admin na variável AllowUsers na linha: 117
#OBSERVAÇÃO: ALTERAR O USUÁRIO DE ACESSO CONFORME A SUA NECESSIDADE
AllowUsers SEU_USUÁRIO admin

#adicionando o grupo Admin na variável AllowGroups na linha: 124
#OBSERVAÇÃO: ALTERAR O GRUPO DE ACESSO CONFORME A SUA NECESSIDADE
AllowGroups SEU_GRUPO_DO_USUÁRIO admin
```
```bash
#salvar e sair do arquivo
ESC SHIFT :x <Enter>
```
```bash
#testando o arquivo de configuração do OpenSSH Server no Ubuntu Server
#opção do comando sshd: -T (text mode check configuration)
#mais informações acesse a documentação oficial em: https://linux.die.net/man/8/sshd
sudo sshd -T
```
```bash
#reiniciar e verificar o status do serviço do OpenSSH Server no Ubuntu Server
#opções do comando systemctl: status (runtime status information), restart (Stop and then 
#start one or more units)
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/systemctl.1.html
sudo systemctl restart ssh
sudo systemctl status ssh
```
```bash
#analisando os Log's e mensagens de erro do Servidor do OpenSSH no Ubuntu Server
#opção do comando journalctl: -t (identifier), x (catalog), e (pager-end), u (unit)
#mais informações acesse a documentação oficial em: https://www.man7.org/linux/man-pages/man1/journalctl.1.html
sudo journalctl -t sshd
sudo journalctl -xeu ssh
```

## 10_ Acessando remotamente o OpenSSH Server via Powershell, PuTTY e Git Bash
```bash
#acessando o OpenSSH via Powershell
Windows
  Pesquisa do Windows
    Powershell
      ssh admin@ENDEREÇO_IPV4_SERVIDOR (alterar para o endereço IPv4 do seu servidor)
```
```bash
#acessando o OpenSSH via PuTTY
Windows
  Pesquisa do Windows
    PuTTY

Category
  Session
    Host Name (or IP address): admin@ENDEREÇO_IPV4_SERVIDOR (alterar para o endereço IPv4 do seu servidor)
    Port: 22
    SSH: On
<Open>
```
```bash
#acessando o OpenSSH via Git Bash no Windows
Windows
  Git Bash
    ssh admin@ENDEREÇO_IPV4_SERVIDOR (alterar o usuário e endereço IPv4 do seu servidor)
```
```bash
#acessando o OpenSSH via Terminal no Linux Mint
Linux
  Terminal: Ctrl + Alt + T
    ssh admin@ENDEREÇO_IPV4_SERVIDOR (alterar o usuário e endereço IPv4 do seu servidor)
```
```bash
#verificando informações detalhadas dos usuários logados no Ubuntu Server
#mais informações veja a documentação oficial em: https://man7.org/linux/man-pages/man1/w.1.html
sudo w
```

## 11_ Analisando os arquivos de Logs do OpenSSH Server no Ubuntu Server
```bash
#analisando os logs de serviço do OpenSSH Server no Ubuntu Server
#opção do comando journalctl: u (unit)
#mais informações acesse a documentação oficial em: https://www.man7.org/linux/man-pages/man1/journalctl.1.html
sudo journalctl -u ssh.service
```
```bash
#analisando e monitorando em tempo real os logs de serviço do OpenSSH Server no Ubuntu Server
#opção do comando journalctl: -f (force), u (unit)
#mais informações acesse a documentação oficial em: https://www.man7.org/linux/man-pages/man1/journalctl.1.html
sudo journalctl -fu ssh.service
```
```bash
#analisando e filtrando os logs de autenticação do OpenSSH Server no Ubuntu Server
#opção do comando journalctl: u (unit)
#opção do redirecionador |: Conecta a saída padrão com a entrada padrão de outro comando
#opção do comando grep: -E (extended-regexp)
#mais informações acesse a documentação oficial em: https://www.man7.org/linux/man-pages/man1/journalctl.1.html
#mais informações veja a documentação oficial em: https://man7.org/linux/man-pages/man1/grep.1.html
sudo journalctl -u ssh.service | grep -E "Accepted|Failed|Invalid user"
```
```bash
#analisando o conteúdo do arquivo de Log de Autenticação do Ubuntu Server
#opção do comando cat: -n (number line)
#mais informações veja a documentação oficial em: https://man7.org/linux/man-pages/man1/cat.1.html
sudo cat -n /var/log/auth.log
```
```bash
#analisando e filtrando o conteúdo do arquivo de Log de Autenticação do Ubuntu Server
#opção do comando grep: -i (ignore-case)
#mais informações veja a documentação oficial em: https://man7.org/linux/man-pages/man1/grep.1.html
sudo grep -i "sshd" /var/log/auth.log
```
```bash
#analisando e filtrando os logs de autenticação do OpenSSH Server no Ubuntu Server
#opção do comando grep: -E (extended-regexp)
#mais informações veja a documentação oficial em: https://man7.org/linux/man-pages/man1/grep.1.html
sudo grep -E "Accepted|Failed|Invalid user" /var/log/auth.log
```
```bash
#analisando e filtrando o conteúdo do arquivo de Log de Sistema do Ubuntu Server
#opção do comando grep: -i (ignore-case)
#mais informações veja a documentação oficial em: https://man7.org/linux/man-pages/man1/grep.1.html
sudo grep -i "ssh" /var/log/syslog
```
```bash
#analisando e filtrando os logs de serviço do OpenSSH Server do UFW no Ubuntu Server
#opção do comando grep: -E (extended-regexp)
#mais informações veja a documentação oficial em: https://man7.org/linux/man-pages/man1/grep.1.html
sudo grep -E 'DPT=22([^0-9]|$)' /var/log/ufw.log
```

---

> **OBSERVAÇÃO IMPORTANTE:** COMENTAR NO VÍDEO DE CONFIGURAÇÃO DO OPENSSH A SEGUINTE FRASE: *Configuração do OpenSSH On-Premises realizado com sucesso!!! Então #BoraParaPrática que #VavaAprova*
>
> COMPARTILHAR O SELO DO DESAFIO NAS SUAS REDES SOCIAIS DO LINKEDIN: `@Robson Vaamonde` E NO INSTAGRAM: `@procedimentoem` MARCANDO COM AS HASHTAGS ABAIXO E COPIANDO O CONTEÚDO ESTUDADO DESSA INSTALAÇÃO: 
>
> #boraparapratica #boraparaprática #vaamonde #robsonvaamonde #vavaaprova #ubuntu #ubuntuserver #ubuntuserver2604 #openssh #opensshubuntu #opensshuntuserver #opensshuntuserver2604
>
> LINK DO SELO: https://github.com/vaamonde/ubuntu-2604/blob/main/selos/19-openssh.png

---
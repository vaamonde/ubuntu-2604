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

**Data de criação:** `21/11/2026`<br>
**Data de atualização:** `06/12/2026`<br>
**Versão:** `0.03`<br>

> __`Testado e homologado no GNU/Linux Ubuntu Server 26.04.x LTS`__

---

> **OBSERVAÇÃO IMPORTANTE:** COMENTAR NO VÍDEO DE CONFIGURAÇÃO DO FAIL2BAN A SEGUINTE FRASE: *Configuração do Fail2Ban On-Premises realizado com sucesso!!! Então #BoraParaPrática que #VavaAprova*
>
> COMPARTILHAR O SELO DO DESAFIO NAS SUAS REDES SOCIAIS DO LINKEDIN: `@Robson Vaamonde` E NO INSTAGRAM: `@procedimentoem` MARCANDO COM AS HASHTAGS ABAIXO E COPIANDO O CONTEÚDO ESTUDADO DESSA INSTALAÇÃO: 
>
> #boraparapratica #boraparaprática #vaamonde #robsonvaamonde #vavaaprova #ubuntu #ubuntuserver #ubuntuserver2604 #fail2ban #fail2banubuntu #fail2banubuntoserver #fail2banubuntuserver2604
>
> LINK DO SELO: https://github.com/vaamonde/ubuntu-2604/blob/main/selos/22-fail2ban.png

---

Release Ubuntu Server 26.04: https://documentation.ubuntu.com/release-notes/26.04/<br>
Releases All Ubuntu Server: https://wiki.ubuntu.com/Releases<br>
Ciclo de Lançamento do Ubuntu Server: https://ubuntu.com/about/release-cycle<br>
Ubuntu Advantage for Infrastructure: https://ubuntu.com/advantage<br>
Site Oficial do Fail2Ban: http://www.fail2ban.org/<br>

**Conteúdo estudado nessa configuração:**<br>
[#00_ Principais arquivos de configuração desse procedimento no Ubuntu Server](#00_-principais-arquivos-de-configuração-desse-procedimento-no-ubuntu-server)<br>
[#01_ Instalando o Fail2Ban no Ubuntu Server](#01_-instalando-o-fail2ban-no-ubuntu-server)<br>
[#02_ Habilitando o Serviço do Fail2Ban no Ubuntu Server](#02_-habilitando-o-serviço-do-fail2ban-no-ubuntu-server)<br>
[#03_ Verificando o Serviço do Fail2Ban no Ubuntu Server](#03_-verificando-o-serviço-do-fail2ban-no-ubuntu-server)<br>
[#04_ Verificando a Versão do Fail2Ban no Ubuntu Server](#04_-verificando-a-versão-do-fail2ban-no-ubuntu-server)<br>
[#05_ Atualizando os arquivos de configuração do Fail2Ban no Ubuntu Server](#05_-atualizando-os-arquivos-de-configuração-do-fail2ban-no-ubuntu-server)<br>
[#06_ Editando os arquivos de configuração do Fail2Ban no Ubuntu Server](#06_-editando-os-arquivos-de-configuração-do-fail2ban-no-ubuntu-server)<br>
[#07_ Configurando o Monitoramento e Jail (Cadeia/Jaula) do serviço do OpenSSH no Ubuntu Server](#07_-configurando-o-monitoramento-e-jail-cadeiajaula-do-serviço-do-openssh-no-ubuntu-server)<br>
[#08_ Reiniciando e Aplicando as novas regras de Jail (Cadeia/Jaula) do Fail2Ban no Ubuntu Server](#08_-reiniciando-e-aplicando-as-novas-regras-de-jail-cadeiajaula-do-fail2ban-no-ubuntu-server)<br>


| **🔐 Tecnologia** | **📖 O que é?** | **🎯 Para que serve?** |
| :---------------- | :-------------- | :--------------------- |
| 🛡️ **Fail2Ban** | Ferramenta de segurança para sistemas GNU/Linux que monitora arquivos de log e identifica atividades suspeitas. | Automatizar a proteção do servidor contra tentativas repetidas de acesso não autorizado. |
| ⚙️ **Jail** | Unidade de monitoramento do Fail2Ban, composta por filtros e ações. | Monitorar um serviço específico, como SSH, e aplicar bloqueios quando necessário. |
---

[![Fail2Ban](http://img.youtube.com/vi//0.jpg)]( "Fail2Ban")

Link da vídeo aula: 

## 00_ Principais arquivos de configuração desse procedimento no Ubuntu Server

| **📁 Diretório/Arquivo** | **📖 Descrição** |
| :----------------------- | :--------------- |
| `/etc/fail2ban/` | 📁 Diretório principal de configuração do Fail2Ban. Armazena os arquivos responsáveis pelas configurações gerais, regras de monitoramento, filtros e ações de segurança. |
| `/etc/fail2ban/fail2ban.conf` | 📄 Arquivo de configuração do serviço Fail2Ban. Define parâmetros gerais de funcionamento, como nível de registro (log), arquivos de PID, socket de comunicação e configurações do processo principal. |
| `/etc/fail2ban/jail.local` | 📄 Arquivo utilizado para personalizar as configurações das jails (cadeias de monitoramento), definindo serviços monitorados, limites de tentativas, intervalos de detecção e duração dos bloqueios. |
| `/etc/fail2ban/jail.d/` | 📁 Diretório que armazena arquivos adicionais de configuração das jails. Permite organizar separadamente as regras de monitoramento de diferentes serviços. |
| `/etc/fail2ban/jail.d/recidive.conf` | 📄 Arquivo de configuração da jail `recidive`, responsável por monitorar endereços IP bloqueados repetidamente por outras jails e aplicar bloqueios adicionais, geralmente por períodos maiores. |
| `/etc/fail2ban/jail.d/sshd.conf` | 📄 Arquivo de configuração da jail `sshd`, responsável por definir as regras de monitoramento das tentativas de autenticação no serviço SSH. |
| `/etc/fail2ban/action.d/` | 📁 Diretório que armazena os arquivos de ações do Fail2Ban. Contém instruções para executar operações como bloquear e desbloquear endereços IP por meio do firewall. |
| `/etc/fail2ban/filter.d/` | 📁 Diretório que armazena os arquivos de filtros do Fail2Ban. Contém padrões e expressões regulares (Regex) utilizados para identificar atividades suspeitas nos arquivos de log. |
| `/var/log/fail2ban.log` | 📄 Arquivo de log do Fail2Ban. Registra eventos do serviço, como inicialização, encerramento, detecção de tentativas suspeitas, bloqueios e desbloqueios de endereços IP. |
| `/var/run/fail2ban/` | 📁 Diretório utilizado para armazenar arquivos de execução do Fail2Ban, como o arquivo PID (identificação do processo) e o socket de comunicação entre o servidor e o cliente. Em sistemas Ubuntu, `/var/run/` normalmente é um link simbólico para `/run/`. |
| `/var/lib/fail2ban/` | 📁 Diretório destinado a armazenar dados persistentes do Fail2Ban, incluindo o banco de dados SQLite3, quando habilitado e configurado. Pode manter informações sobre eventos e bloqueios entre reinicializações. |
---

## 01_ Instalando o Fail2Ban no Ubuntu Server
```bash
#atualizando as lista do Apt do sources.list no Ubuntu Server
#opção do comando apt: update (Resynchronize the package index files from their sources)
#mais informações acesse a documentação oficial em: https://manpages.ubuntu.com/manpages/resolute/man8/apt.8.html
sudo apt update
```
```bash
#instalando o Fail2Ban no Ubuntu Server
#opção do comando apt: install (install is followed by one or more package names)
#mais informações acesse a documentação oficial em: https://manpages.ubuntu.com/manpages/resolute/man8/apt.8.html
sudo apt install fail2ban
```

## 02_ Habilitando o Serviço do Fail2Ban no Ubuntu Server
```bash
#habilitando o serviço do Fail2Ban no Ubuntu Server
#opção do comando systemctl: daemon-reload (Reload the systemd manager configuration), 
#enable (Enable one or more units), start (Start (activate) one or more units)
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/systemctl.1.html
sudo systemctl daemon-reload
sudo systemctl enable fail2ban
sudo systemctl start fail2ban
```

## 03_ Verificando o Serviço do Fail2Ban no Ubuntu Server
```bash
#verificando o serviço do Fail2Ban no Ubuntu Server
#opções do comando systemctl: status (runtime status information), restart (Stop and then start
#one or more units), stop (Stop (deactivate) one or more units), start (Start (activate) one or
#more units)
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/systemctl.1.html
sudo systemctl status fail2ban
sudo systemctl restart fail2ban
sudo systemctl reload fail2ban
sudo systemctl stop fail2ban
sudo systemctl start fail2ban
```
```bash
#analisando os Log's e mensagens de erro do Fail2Ban no Ubuntu Server
#opção do comando journalctl: -x (catalog), -e (pager-end), -u (unit)
#mais informações acesse a documentação oficial em: https://www.man7.org/linux/man-pages/man1/journalctl.1.html
sudo journalctl -xeu fail2ban
```

## 04_ Verificando a Versão do Fail2Ban no Ubuntu Server

> **OBSERVAÇÃO IMPORTANTE:** Por que sempre é necessário verificar a versão do serviço de rede que você está implementando ou configurando no Servidor Ubuntu Server, devido as famosas falhas de segurança chamadas de: *CVE (Common Vulnerabilities and Exposures)*, com base na versão utilizada podemos pesquisar no site do **Ubuntu Security CVE Reports:** https://ubuntu.com/security/cves as falhas de segurança encontradas e corrigidas da versão do nosso aplicativo, o que ela afeta, se foi corrigida e como aplicar a correção.

```bash
#verificando a versão do Fail2Ban  no Ubuntu Server
#opção do comando fail2ban-client: -V (version)
#mais informações acesse a documentação oficial em: https://linux.die.net/man/1/fail2ban-client
sudo fail2ban-client -V
```

## 05_ Atualizando os arquivos de configuração do Fail2Ban no Ubuntu Server
```bash
#atualizando o arquivo de configuração do Fail2Ban Local do Github
#opção do comando wget: -v (verbose), -O (output file)
#mais informações acesse a documentação oficial em: https://linux.die.net/man/1/wget
sudo wget -v -O /etc/fail2ban/fail2ban.local https://raw.githubusercontent.com/vaamonde/ubuntu-2604/main/conf/fail2ban.local
```
```bash
#atualizando o arquivo de configuração do Jail (Cadeia/Jaula) Local do Fail2Ban do Github
#opção do comando wget: -v (verbose), -O (output file)
#mais informações acesse a documentação oficial em: https://linux.die.net/man/1/wget
sudo wget -v -O /etc/fail2ban/jail.local https://raw.githubusercontent.com/vaamonde/ubuntu-2604/main/conf/jail.local
```
```bash
#atualizando o arquivo de configuração de Reincidência do Fail2Ban do Github
#opção do comando wget: -v (verbose), -O (output file)
#mais informações acesse a documentação oficial em: https://linux.die.net/man/1/wget
sudo wget -v -O /etc/fail2ban/jail.d/recidive.conf https://raw.githubusercontent.com/vaamonde/ubuntu-2604/main/conf/recidive.conf
```
```bash
#atualizando o arquivo de configuração do Jail (Cadeia/Jaula) do OpenSSH do Github
#opção do comando wget: -v (verbose), -O (output file)
#mais informações acesse a documentação oficial em: https://linux.die.net/man/1/wget
sudo wget -v -O /etc/fail2ban/jail.d/sshd.conf https://raw.githubusercontent.com/vaamonde/ubuntu-2604/main/conf/sshd.conf
```

## 06_ Editando os arquivos de configuração do Fail2Ban no Ubuntu Server

> **OBSERVAÇÃO:** o `fail2ban.local` configura somente o **serviço** (log, socket, banco). As regras de banimento ficam no `jail.local` e no diretório `jail.d/`.

```bash
#editar o arquivo de configuração padrão do Fail2Ban no Ubuntu Server
#mais informações acesse a documentação oficial em: https://linux.die.net/man/1/vi
sudo vim /etc/fail2ban/fail2ban.local
```
```bash
#habilitando o número de linhas do arquivo fail2ban.local
ESC SHIFT :set number <Enter>
```
```bash
#entrando no modo de edição do editor de texto VIM
INSERT
```
```bash
#Configuração das opções de Log do Fail2Ban na linha: 18
loglevel = INFO
logtarget = /var/log/fail2ban.log
syslogsocket = auto
```
```bash
#salvar e sair do arquivo
ESC SHIFT :x <Enter>
```
```bash
#editar o arquivo de configuração padrão do Jail (Cadeia/Jaula) do Fail2Ban no Ubuntu Server
#mais informações acesse a documentação oficial em: https://linux.die.net/man/1/vi
sudo vim /etc/fail2ban/jail.local
```
```bash
#habilitando o número de linhas do arquivo jail.local
ESC SHIFT :set number <Enter>
```
```bash
#entrando no modo de edição do editor de texto VIM
INSERT
```
```bash
#alterar a linha: 18 conforme sua necessidade de liberação de endereços
#Configuração dos endereços IPv4 e IPv6 sem banimento do Fail2Ban
ignoreip = 127.0.0.1/8 ::1
#
#alterar as linhas: 21 até 23 conforme sua necessidade de tempo de Banimento
#Configurações globais de banimento do Fail2Ban
bantime = 1h
findtime = 10m
maxretry = 3
```
```bash
#salvar e sair do arquivo
ESC SHIFT :x <Enter>
```
```bash
#editar o arquivo de configuração padrão do Recidive (Reincidência) do Fail2Ban
#mais informações acesse a documentação oficial em: https://linux.die.net/man/1/vi
sudo vim /etc/fail2ban/jail.d/recidive.conf
```
```bash
#habilitando o número de linhas do arquivo recidive.conf
ESC SHIFT :set number <Enter>
```
```bash
#entrando no modo de edição do editor de texto VIM
INSERT
```
```bash
#alterar as linhas: 32 até 34 conforme sua necessidade de tempo de Banimento
#Configurações globais de banimento da Reincidência do Fail2Ban
findtime = 7d
bantime = 7d
maxretry = 5
```
```bash
#salvar e sair do arquivo
ESC SHIFT :x <Enter>
```
```bash
#verificando as configurações dos arquivos do Fail2Ban no Ubuntu Server
#opção do comando fail2ban-client: -t (test configuration)
#mais informações acesse a documentação oficial em: https://linux.die.net/man/1/fail2ban-client
sudo fail2ban-client -t
```

## 07_ Configurando o Monitoramento e Jail (Cadeia/Jaula) do serviço do OpenSSH no Ubuntu Server
```bash
#removendo o arquivo de Jail padrão do Fail2Ban no Ubuntu Server
#opção do comando rm: -v (verbose)
#mais informações acesse a documentação oficial em: https://www.man7.org/linux/man-pages/man1/rm.1.html
sudo rm -v /etc/fail2ban/jail.d/defaults-debian.conf
```
```bash
#editar o arquivo de configuração do Jail do OpenSSH Server
#mais informações acesse a documentação oficial em: https://linux.die.net/man/1/vi
sudo vim /etc/fail2ban/jail.d/sshd.conf
```
```bash
#habilitando o número de linhas do arquivo sshd.conf
ESC SHIFT :set number <Enter>
```
```bash
#entrando no modo de edição do editor de texto VIM
INSERT
```
```bash
#alterar as linhas: 29 até 44 conforme sua necessidade de tempo de Banimento
# Modo do filtro: aggressive (falhas de senha, varreduras e erros de negociação do SSH)
mode = aggressive
# Número máximo de tentativas falhas permitidas antes de aplicar o banimento
maxretry = 3
# Janela de tempo (10 minutos) para contar as tentativas falhas
findtime = 10m
# Tempo de banimento do IP ofensivo (1 hora)
bantime = 1h
# Ação aplicada no banimento; aqui, integra com o UFW para bloquear o IP
banaction = ufw
```
```bash
#salvar e sair do arquivo
ESC SHIFT :x <Enter>
```
```bash
#verificando as configurações dos arquivos do Fail2Ban no Ubuntu Server
#opção do comando fail2ban-client: -t (test configuration)
#mais informações acesse a documentação oficial em: https://linux.die.net/man/1/fail2ban-client
sudo fail2ban-client -t
```

## 08_ Reiniciando e Aplicando as novas regras de Jail (Cadeia/Jaula) do Fail2Ban no Ubuntu Server
```bash
#reiniciando o serviço do Fail2Ban no Ubuntu Server
#opções do comando systemctl: status (runtime status information), restart (Stop and then 
#start one or more units)
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/systemctl.1.html
sudo systemctl restart fail2ban
sudo systemctl status fail2ban
```
```bash
#testando a comunicação do Fail2Ban Client com o Fail2Ban Server no Ubuntu Server
#opção do comando fail2ban-client: ping (tests if the server is alive)
#mais informações acesse a documentação oficial em: https://linux.die.net/man/1/fail2ban-client
sudo fail2ban-client ping
```
```bash
#verificando o status de todos os Jails (Cadeias/Jaulas) do Fail2Ban
#opção do comando fail2ban-client: status (gets the current status of the server)
#mais informações acesse a documentação oficial em: https://linux.die.net/man/1/fail2ban-client
sudo fail2ban-client status
```

Entendendo a saída do comando: __`fail2ban-client status`__<br>
| **Campo** | **Valor** | **Descrição** |
| :-------- | :-------- | :------------ |
| 📊 **Status** | `Status` | Indica o início das informações sobre o estado atual do Fail2Ban. |
| 🔢 **Number of jail** | `2` | Informa que existem **2 jails (cadeias de monitoramento)** configuradas e ativas no Fail2Ban. Cada jail monitora um serviço ou fonte de log para identificar tentativas de acesso suspeitas. |
| 🛡️ **Jail list** | `recidive, sshd` | Lista as duas jails em funcionamento: **`recidive`** monitora reincidências de endereços IP que já foram bloqueados por outras jails; **`sshd`** monitora tentativas de autenticação no serviço SSH e pode bloquear IPs que excedam o limite de falhas configurado. |
---

```bash
#verificando o status do Jail (Cadeia/Jaula) do serviço do OpenSSH no Fail2Ban
#opção do comando fail2ban-client: status (gets the current status of the server), 
#sshd (gets the current status of <JAIL>)
#mais informações acesse a documentação oficial em: https://linux.die.net/man/1/fail2ban-client
sudo fail2ban-client status sshd
```

Entendendo a saída do comando: __`fail2ban-client status sshd`__
| **Campo** | **Valor** | **Descrição** |
| :-------- | :-------- | :------------ |
| 🛡️ **Status for the jail** | `sshd` | Identifica a jail (cadeia de monitoramento) chamada `sshd`, responsável por monitorar tentativas de autenticação no serviço SSH. |
| 🔍 **Filter** | — | Seção que apresenta as informações do filtro responsável por analisar os registros de autenticação e identificar tentativas de acesso suspeitas. |
| ⚠️ **Currently failed** | `0` | Quantidade de tentativas de autenticação que falharam e estão sendo contabilizadas atualmente pelo filtro. |
| 📊 **Total failed** | `0` | Total de tentativas de autenticação malsucedidas contabilizadas pelo filtro desde que a jail foi iniciada. |
| 📋 **Journal matches** | `_SYSTEMD_UNIT=ssh.service + _COMM=sshd + _COMM=sshd-session` | Critérios utilizados para selecionar, no journal do systemd, os registros relacionados ao serviço SSH e aos processos `sshd` e `sshd-session`. |
| ⚙️ **Actions** | — | Seção que apresenta as informações das ações executadas pela jail, como o bloqueio de endereços IP que excedem o limite de falhas configurado. |
| 🚫 **Currently banned** | `0` | Quantidade de endereços IP que estão bloqueados atualmente pela jail `sshd`. |
| 📈 **Total banned** | `0` | Total de endereços IP bloqueados pela jail desde que ela foi iniciada. |
| 🌐 **Banned IP list** | *(vazio)* | Lista dos endereços IP atualmente bloqueados pela jail. Como o campo está vazio, nenhum endereço IP está bloqueado neste momento. |
---


> **OBSERVAÇÃO IMPORTANTE:** COMENTAR NO VÍDEO DE CONFIGURAÇÃO DO FAIL2BAN A SEGUINTE FRASE: *Configuração do Fail2Ban On-Premises realizado com sucesso!!! Então #BoraParaPrática que #VavaAprova*
>
> COMPARTILHAR O SELO DO DESAFIO NAS SUAS REDES SOCIAIS DO LINKEDIN: `@Robson Vaamonde` E NO INSTAGRAM: `@procedimentoem` MARCANDO COM AS HASHTAGS ABAIXO E COPIANDO O CONTEÚDO ESTUDADO DESSA INSTALAÇÃO: 
>
> #boraparapratica #boraparaprática #vaamonde #robsonvaamonde #vavaaprova #ubuntu #ubuntuserver #ubuntuserver2604 #fail2ban #fail2banubuntu #fail2banubuntoserver #fail2banubuntuserver2604
>
> LINK DO SELO: https://github.com/vaamonde/ubuntu-2604/blob/main/selos/22-fail2ban.png

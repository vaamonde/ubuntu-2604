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

**Data de criação:** `14/12/2026`<br>
**Data de atualização:** `14/12/2026`<br>
**Versão:** `0.01`<br>

> __`Testado e homologado no GNU/Linux Ubuntu Server 26.04.x LTS`__

---

> **OBSERVAÇÃO IMPORTANTE:** COMENTAR NO VÍDEO DE CONFIGURAÇÃO DO SYSLOG A SEGUINTE FRASE: *Configuração do Syslog On-Premises realizado com sucesso!!! Então #BoraParaPrática que #VavaAprova*
>
> COMPARTILHAR O SELO DO DESAFIO NAS SUAS REDES SOCIAIS DO LINKEDIN: `@Robson Vaamonde` E NO INSTAGRAM: `@procedimentoem` MARCANDO COM AS HASHTAGS ABAIXO E COPIANDO O CONTEÚDO ESTUDADO DESSA INSTALAÇÃO: 
>
> #boraparapratica #boraparaprática #vaamonde #robsonvaamonde #vavaaprova #ubuntu #ubuntuserver #ubuntuserver2604 #syslog #rsyslog #journald #syslogubuntu #syslogubuntuserver #syslogubuntuserver2604
>
> LINK DO SELO: https://github.com/vaamonde/ubuntu-2604/blob/main/selos/25-syslog.png

---

Release Ubuntu Server 26.04: https://documentation.ubuntu.com/release-notes/26.04/<br>
Releases All Ubuntu Server: https://wiki.ubuntu.com/Releases<br>
Ciclo de Lançamento do Ubuntu Server: https://ubuntu.com/about/release-cycle<br>
Ubuntu Advantage for Infrastructure: https://ubuntu.com/advantage<br>
Documentação do Rsyslog: https://www.rsyslog.com/doc/<br>
Documentação do Journald: https://www.freedesktop.org/software/systemd/man/latest/journald.conf.html<br>
Documentação do Logrotate: https://man7.org/linux/man-pages/man8/logrotate.8.html<br>

**Conteúdo estudado nessa configuração:**<br>
[#00_ Principais arquivos de configuração desse procedimento no Ubuntu Server](#00_-principais-arquivos-de-configuração-desse-procedimento-no-ubuntu-server)<br>
[#01_ Entendendo o fluxo dos logs do Ubuntu Server](#01_-entendendo-o-fluxo-dos-logs-do-ubuntu-server)<br>
[#02_ Verificando o Rsyslog e o Journald no Ubuntu Server](#02_-verificando-o-rsyslog-e-o-journald-no-ubuntu-server)<br>
[#03_ Verificando se o Rsyslog escuta na rede no Ubuntu Server](#03_-verificando-se-o-rsyslog-escuta-na-rede-no-ubuntu-server)<br>
[#04_ Verificando o usuário e as permissões dos logs no Ubuntu Server](#04_-verificando-o-usuário-e-as-permissões-dos-logs-no-ubuntu-server)<br>
[#05_ Ajustando as permissões dos logs do TCP Wrappers no Ubuntu Server](#05_-ajustando-as-permissões-dos-logs-do-tcp-wrappers-no-ubuntu-server)<br>
[#06_ Configurando a rotação dos logs do TCP Wrappers no Ubuntu Server](#06_-configurando-a-rotação-dos-logs-do-tcp-wrappers-no-ubuntu-server)<br>
[#07_ Configurando o armazenamento do Journald no Ubuntu Server](#07_-configurando-o-armazenamento-do-journald-no-ubuntu-server)<br>
[#08_ Auditando a configuração dos logs com o AuditD e o AIDE no Ubuntu Server](#08_-auditando-a-configuração-dos-logs-com-o-auditd-e-o-aide-no-ubuntu-server)<br>
[#09_ Testando o registro dos logs no Ubuntu Server](#09_-testando-o-registro-dos-logs-no-ubuntu-server)<br>
[#10_ Verificando o acesso aos logs para o Ubuntu Log Auditor no Ubuntu Server](#10_-verificando-o-acesso-aos-logs-para-o-ubuntu-log-auditor-no-ubuntu-server)<br>
[#11_ Entendendo as Facilities e as Prioridades do Syslog no Ubuntu Server](#11_-entendendo-as-facilities-e-as-prioridades-do-syslog-no-ubuntu-server)<br>
--

| **🔐 Tecnologia** | **📖 O que é?** | **🎯 Para que serve?** |
| :---------------- | :-------------- | :--------------------- |
| **Syslog** | Padrão de registro e envio de mensagens de log do GNU/Linux, organizado por *facility* (origem) e *priority* (gravidade). | Padronizar como serviços e o kernel registram eventos. |
| **Rsyslog** | Implementação do Syslog usada no Ubuntu. Recebe as mensagens e grava em arquivos de texto em `/var/log`. | Gerar os arquivos `auth.log`, `syslog`, `kern.log` e `ufw.log`. |
| **Journald** | Serviço do systemd que guarda os logs em formato binário (journal), com metadados de cada serviço. | Consultar logs com `journalctl` e alimentar o Rsyslog. |
| **Logrotate** | Utilitário de rotação, compactação e remoção de logs antigos. | Evitar que os logs encham o disco e manter o histórico organizado. |

> **OBSERVAÇÃO IMPORTANTE:** O objetivo do hardening do Syslog é garantir que os eventos dos serviços que você já configurou (UFW, OpenSSH, TCP Wrappers, Fail2Ban, AuditD e AIDE) sejam **registrados, protegidos contra leitura indevida, mantidos por tempo definido e auditados**. É a base para o último procedimento do curso, o **Ubuntu Log Auditor**, que lê esses mesmos arquivos.

---

[![Syslog](http://img.youtube.com/vi//0.jpg)]( "Syslog")

Link da vídeo aula: 

## 00_ Principais arquivos de configuração desse procedimento no Ubuntu Server

| **📁 Diretório/Arquivo** | **📖 Descrição** |
| :----------------------- | :--------------- |
| ⚙️ **`/etc/rsyslog.conf`** | Arquivo principal de configuração do Rsyslog. Define os módulos carregados, o usuário que executa o serviço e as permissões padrão dos arquivos de log. |
| 📋 **`/etc/rsyslog.d/`** | Diretório de regras do Rsyslog. Contém, por exemplo, `50-default.conf` (`auth.log`, `syslog`, `kern.log`) e `20-ufw.conf` (`ufw.log`). |
| ⚙️ **`/etc/systemd/journald.conf`** | Arquivo principal do Journald (valores padrão do pacote, não é alterado). |
| 📋 **`/etc/systemd/journald.conf.d/50-srvvaamonde.conf`** | Arquivo de personalização do Journald desse procedimento (armazenamento persistente e limitado). |
| 📋 **`/usr/lib/systemd/journald.conf.d/syslog.conf`** | Arquivo do pacote que habilita o encaminhamento do Journald para o Rsyslog (`ForwardToSyslog=yes`). |
| 🔄 **`/etc/logrotate.conf`** | Arquivo principal do Logrotate. |
| 📋 **`/etc/logrotate.d/`** | Diretório com a rotação de cada serviço, incluindo o arquivo `tcpwrappers` criado nesse procedimento. |
| 🗄️ **`/var/log/`** | Diretório dos logs do sistema (`auth.log`, `syslog`, `kern.log`, `ufw.log`, `fail2ban.log`, `deny.log`, `allow-ssh.log`). |
| 🗄️ **`/var/log/journal/`** | Diretório do journal persistente do Journald. |
| 🗄️ **`/var/log/audit/`** | Diretório do log do AuditD. |
| 🗄️ **`/var/log/aide/`** | Diretório dos relatórios da verificação diária do AIDE. |
| 📝 **`/etc/audit/rules.d/50-srvvaamonde.rules`** | Regras do AuditD, atualizadas com a seção 11 (auditoria da configuração de logs). |
| 📝 **`/etc/aide/aide.conf`** | Configuração do AIDE, atualizada com a seção 11 (integridade da configuração de logs). |
---

## 01_ Entendendo o fluxo dos logs do Ubuntu Server

| **🧩 Serviço** | **📝 Arquivo de log** | **⚙️ Quem grava** | **🔎 Configurado em** |
| :------------- | :-------------------- | :---------------- | :-------------------- |
| **Sistema (geral)** | `/var/log/syslog` | Rsyslog (recebe do Journald) | `/etc/rsyslog.d/50-default.conf` |
| **OpenSSH, sudo, PAM** | `/var/log/auth.log` | Rsyslog (facility `auth` e `authpriv`) | `/etc/rsyslog.d/50-default.conf` e `LogLevel VERBOSE` no `sshd_config` |
| **Kernel** | `/var/log/kern.log` | Rsyslog | `/etc/rsyslog.d/50-default.conf` |
| **UFW (Firewall)** | `/var/log/ufw.log` | Rsyslog (mensagens `[UFW ...]` do kernel) | `/etc/rsyslog.d/20-ufw.conf` e `ufw logging` |
| **TCP Wrappers** | `/var/log/deny.log` e `/var/log/allow-ssh.log` | Comando `spawn` (`echo >>`), **não passa pelo Rsyslog** | `/etc/hosts.deny` e `/etc/hosts.allow` |
| **Fail2Ban** | `/var/log/fail2ban.log` | O próprio Fail2Ban | `logtarget` no `fail2ban.local` |
| **AuditD** | `/var/log/audit/audit.log` | O próprio AuditD | `log_file` e `log_group` no `auditd.conf` |
| **AIDE** | `/var/log/aide/` | Script `dailyaidecheck` | `/etc/default/aide` |

> **OBSERVAÇÃO IMPORTANTE:** Os arquivos do TCP Wrappers, do Fail2Ban, do AuditD e do AIDE **não são gravados pelo Rsyslog**. Por isso o hardening deles (permissões e rotação) é feito separadamente, nas seções 05 e 06 desse procedimento.

## 02_ Verificando o Rsyslog e o Journald no Ubuntu Server
```bash
#verificando o status do serviço do Rsyslog no Ubuntu Server
#opção do comando systemctl: status (runtime status information), --no-pager (do not pipe output into a pager)
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/systemctl.1.html
sudo systemctl status rsyslog --no-pager
```
```bash
#verificando a versão do Rsyslog instalado no Ubuntu Server
#opção do comando rsyslogd: -v (print version and exit)
#mais informações acesse a documentação oficial em: https://manpages.ubuntu.com/manpages/resolute/man8/rsyslogd.8.html
sudo rsyslogd -v
```
```bash
#verificando o status do serviço do Journald no Ubuntu Server
#opção do comando systemctl: status (runtime status information), --no-pager (do not pipe output into a pager)
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/systemctl.1.html
sudo systemctl status systemd-journald --no-pager
```
```bash
#verificando o espaço em disco ocupado pelo journal no Ubuntu Server
#opção do comando journalctl: --disk-usage (show current disk usage of all journal files)
#mais informações acesse a documentação oficial em: https://www.man7.org/linux/man-pages/man1/journalctl.1.html
sudo journalctl --disk-usage
```

> **OBSERVAÇÃO IMPORTANTE:** Na instalação **Desktop** do Ubuntu o Rsyslog não vem instalado e os logs ficam somente no journal. No Ubuntu Server ele normalmente já está instalado, mas imagens mínimas ou de provedores de Cloud podem não incluí-lo. Se o serviço não existir no seu servidor, instale e habilite: `sudo apt install rsyslog` e `sudo systemctl enable --now rsyslog`. Sem o Rsyslog os arquivos `auth.log`, `syslog` e `ufw.log` **não são gerados**.

## 03_ Verificando se o Rsyslog escuta na rede no Ubuntu Server
```bash
#verificando se o Rsyslog está escutando portas de rede no Ubuntu Server
#opções do comando ss: -t (tcp), -u (udp), -l (listening), -p (processes), -n (numeric)
#opção do redirecionador | (piper): Conecta a saída padrão com a entrada padrão de outro comando
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man8/ss.8.html
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/grep.1.html
sudo ss -tulpn | grep -i rsyslog
```
```bash
#verificando se os módulos de recebimento pela rede estão carregados no Rsyslog
#opções do comando grep: -n (line number), -E (extended regexp), -i (ignore case)
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/grep.1.html
sudo grep -nEi 'imudp|imtcp|imrelp' /etc/rsyslog.conf /etc/rsyslog.d/*.conf
```

> **OBSERVAÇÃO IMPORTANTE:** O primeiro comando **não deve retornar nada**: o Rsyslog do servidor não deve aceitar mensagens da rede (portas `514/udp`, `514/tcp` ou `6514/tcp`), a menos que ele seja o servidor central de logs. No segundo comando as linhas dos módulos `imudp`, `imtcp` e `imrelp` devem aparecer **comentadas** (começando com `#`) ou não existir. Um Rsyslog aberto na rede permite que qualquer equipamento injete mensagens falsas nos seus logs.

## 04_ Verificando o usuário e as permissões dos logs no Ubuntu Server
```bash
#verificando o usuário e o grupo do processo do Rsyslog no Ubuntu Server
#opção do comando ps: -C (select by command name), -o (user-defined format)
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/ps.1.html
ps -C rsyslogd -o user,group,pid,cmd
```
```bash
#verificando as diretivas de usuário e de permissão dos arquivos criados pelo Rsyslog
#opções do comando grep: -n (line number), -E (extended regexp), -i (ignore case)
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/grep.1.html
sudo grep -nEi 'FileOwner|FileGroup|FileCreateMode|DirCreateMode|Umask|PrivDrop' /etc/rsyslog.conf
```
```bash
#verificando as permissões do diretório /var/log no Ubuntu Server
#opção do comando ls: -l (use a long listing format), -d (list directories themselves)
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/ls.1.html
ls -ld /var/log
```
```bash
#verificando os membros do grupo syslog e do grupo adm no Ubuntu Server
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/getent.1.html
getent group syslog adm
```
```bash
#verificando as permissões dos arquivos de log do Ubuntu Server
#opção do comando ls: -l (use a long listing format)
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/ls.1.html
sudo ls -l /var/log/auth.log /var/log/syslog /var/log/kern.log /var/log/ufw.log /var/log/fail2ban.log /var/log/deny.log /var/log/allow-ssh.log
```

> **OBSERVAÇÃO IMPORTANTE:** No Ubuntu o Rsyslog **não executa como `root`**: ele abandona os privilégios e roda como o usuário `syslog`. Os arquivos que ele cria (`auth.log`, `syslog`, `kern.log`) devem estar com dono `syslog`, grupo `adm` e permissão `0640` (`-rw-r-----`), ou seja, somente o Rsyslog escreve e somente o grupo `adm` lê. O diretório `/var/log` pertence ao grupo `syslog` com permissão de escrita para ele, para que o Rsyslog consiga criar arquivos. **Nenhum usuário comum deve ser membro do grupo `syslog`**, pois poderia criar e apagar logs. Os membros do grupo `adm` podem **ler** os logs (o usuário criado na instalação costuma estar nesse grupo).

> **OBSERVAÇÃO IMPORTANTE:** Procure no resultado qualquer arquivo de log com permissão para **"outros"** (`-rw-r--r--`, por exemplo). Logs de autenticação, firewall e auditoria revelam usuários, endereços IP e serviços do servidor, e não devem ser lidos por qualquer usuário.

## 05_ Ajustando as permissões dos logs do TCP Wrappers no Ubuntu Server

> **OBSERVAÇÃO IMPORTANTE:** Os arquivos `deny.log` e `allow-ssh.log` são criados pelo comando `spawn` (`>> /var/log/deny.log`), que executa como `root` com a máscara padrão (`umask 022`). Isso os deixa com permissão `0644`, **legíveis por qualquer usuário**. Vamos criá-los antecipadamente com a permissão correta (`0640`, dono `root`, grupo `adm`). O `>>` acrescenta ao arquivo existente e mantém as permissões definidas.

```bash
#criando os arquivos de log do TCP Wrappers com as permissões corretas no Ubuntu Server
#opção do comando touch: cria o arquivo vazio se ele não existir
#opção do comando chown: root:adm (define o dono root e o grupo adm)
#opção do comando chmod: 0640 (leitura e escrita para o dono, leitura para o grupo, nada para outros)
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/touch.1.html
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/chown.1.html
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/chmod.1.html
sudo touch /var/log/deny.log /var/log/allow-ssh.log
sudo chown root:adm /var/log/deny.log /var/log/allow-ssh.log
sudo chmod 0640 /var/log/deny.log /var/log/allow-ssh.log
```
```bash
#verificando as permissões dos arquivos de log do TCP Wrappers no Ubuntu Server
#opção do comando ls: -l (use a long listing format)
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/ls.1.html
sudo ls -l /var/log/deny.log /var/log/allow-ssh.log
```

## 06_ Configurando a rotação dos logs do TCP Wrappers no Ubuntu Server
```bash
#verificando a rotação dos logs que já existem no Ubuntu Server
#opção do comando ls: -l (use a long listing format)
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/ls.1.html
sudo ls -l /etc/logrotate.d/
```
```bash
#atualizando o arquivo de rotação dos logs do TCP Wrappers do Github
#opção do comando wget: -v (verbose), -O (output file)
#mais informações acesse a documentação oficial em: https://linux.die.net/man/1/wget
sudo wget -v -O /etc/logrotate.d/tcpwrappers https://raw.githubusercontent.com/vaamonde/ubuntu-2604/main/conf/tcpwrappers
```
```bash
#ajustando o dono e as permissões do arquivo de rotação (não pode ter escrita para grupo e outros)
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/chmod.1.html
sudo chown root:root /etc/logrotate.d/tcpwrappers
sudo chmod 0644 /etc/logrotate.d/tcpwrappers
```
```bash
#editar o arquivo de rotação dos logs do TCP Wrappers no Ubuntu Server
#mais informações acesse a documentação oficial em: https://linux.die.net/man/1/vi
sudo vim /etc/logrotate.d/tcpwrappers
```
```bash
#habilitando o número de linhas do arquivo tcpwrappers
ESC SHIFT :set number <Enter>
```
```bash
#entrando no modo de edição do editor de texto VIM
INSERT
```
```bash
#alterar, se necessário, a frequência (daily, weekly, monthly) e a quantidade de arquivos mantidos (rotate)
weekly
rotate 8
```
```bash
#salvar e sair do arquivo
ESC SHIFT :x <Enter>
```
```bash
#testando a rotação sem executar (modo de depuração) no Ubuntu Server
#opção do comando logrotate: -d (debug: não altera nenhum arquivo, apenas mostra o que seria feito)
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man8/logrotate.8.html
sudo logrotate -d /etc/logrotate.d/tcpwrappers
```
```bash
#forçando uma rotação de teste no Ubuntu Server
#opção do comando logrotate: -f (force: força a rotação mesmo que ainda não seja o momento), -v (verbose)
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man8/logrotate.8.html
sudo logrotate -fv /etc/logrotate.d/tcpwrappers
```
```bash
#verificando os arquivos rotacionados e as permissões do novo arquivo no Ubuntu Server
#opção do comando ls: -l (use a long listing format)
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/ls.1.html
sudo ls -l /var/log/deny.log* /var/log/allow-ssh.log*
```

> **OBSERVAÇÃO IMPORTANTE:** Sem esse arquivo os logs do TCP Wrappers **crescem sem limite** e nunca são compactados. O `delaycompress` mantém o arquivo `.1` sem compactar e compacta a partir do `.2.gz`, que é o formato que o Ubuntu Log Auditor lê (campo `rotated` das configurações). O arquivo novo é criado com `0640 root:adm`, mantendo a permissão da seção 05.

## 07_ Configurando o armazenamento do Journald no Ubuntu Server
```bash
#criando o diretório de personalização do Journald no Ubuntu Server
#opção do comando mkdir: -p (no error if existing, make parent directories as needed), -v (verbose)
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/mkdir.1.html
sudo mkdir -pv /etc/systemd/journald.conf.d
```
```bash
#atualizando o arquivo de configuração do Journald do Github
#opção do comando wget: -v (verbose), -O (output file)
#mais informações acesse a documentação oficial em: https://linux.die.net/man/1/wget
sudo wget -v -O /etc/systemd/journald.conf.d/50-srvvaamonde.conf https://raw.githubusercontent.com/vaamonde/ubuntu-2604/main/conf/50-srvvaamonde-journald.conf
```
```bash
#editar o arquivo de configuração do Journald no Ubuntu Server
#mais informações acesse a documentação oficial em: https://linux.die.net/man/1/vi
sudo vim /etc/systemd/journald.conf.d/50-srvvaamonde.conf
```
```bash
#habilitando o número de linhas do arquivo 50-srvvaamonde.conf
ESC SHIFT :set number <Enter>
```
```bash
#entrando no modo de edição do editor de texto VIM
INSERT
```
```bash
#alterar, se necessário, os limites de espaço de acordo com o tamanho da partição /var/log
SystemMaxUse=500M
SystemKeepFree=1G
SystemMaxFileSize=50M
MaxRetentionSec=3month
```
```bash
#salvar e sair do arquivo
ESC SHIFT :x <Enter>
```
```bash
#verificando a configuração final do Journald (arquivo principal e todos os drop-ins)
#opção do comando systemd-analyze: cat-config (show configuration file and drop-ins)
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/systemd-analyze.1.html
sudo systemd-analyze cat-config systemd/journald.conf
```
```bash
#reiniciando o serviço do Journald no Ubuntu Server
#opção do comando systemctl: restart (Stop and then start one or more units)
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/systemctl.1.html
sudo systemctl restart systemd-journald
```
```bash
#gravando no disco o journal que estava somente na memória (/run/log/journal)
#opção do comando journalctl: --flush (flush all journal data from /run into /var)
#mais informações acesse a documentação oficial em: https://www.man7.org/linux/man-pages/man1/journalctl.1.html
sudo journalctl --flush
```
```bash
#verificando se o diretório do journal persistente foi criado e o espaço ocupado
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/ls.1.html
sudo ls -ld /var/log/journal
sudo journalctl --disk-usage
```
```bash
#verificando a integridade dos arquivos do journal
#opção do comando journalctl: --verify (check the journal file for internal consistency)
#mais informações acesse a documentação oficial em: https://www.man7.org/linux/man-pages/man1/journalctl.1.html
sudo journalctl --verify
```
```bash
#listando as inicializações registradas (após reiniciar o servidor, deve aparecer mais de uma)
#opção do comando journalctl: --list-boots (show a tabular list of boot numbers)
#mais informações acesse a documentação oficial em: https://www.man7.org/linux/man-pages/man1/journalctl.1.html
sudo journalctl --list-boots
```

> **OBSERVAÇÃO IMPORTANTE:** O Ubuntu já instala o arquivo `/usr/lib/systemd/journald.conf.d/syslog.conf` com `ForwardToSyslog=yes`. É ele que **alimenta o Rsyslog** (`auth.log`, `syslog`, `ufw.log`). **Não desabilite** esse parâmetro. Os arquivos do diretório `journald.conf.d/` são lidos depois do arquivo principal e substituem os valores dele, por isso a personalização é feita no arquivo `50-srvvaamonde.conf` e o `journald.conf` do pacote não é alterado.

> **OBSERVAÇÃO IMPORTANTE:** Com `Storage=persistent` os logs sobrevivem à reinicialização do servidor, o que permite investigar um incidente que tenha reiniciado ou derrubado o servidor. Os limites `SystemMaxUse` e `SystemKeepFree` evitam que o journal encha o disco. Em servidores em Cloud com disco pequeno, reduza esses valores.

## 08_ Auditando a configuração dos logs com o AuditD e o AIDE no Ubuntu Server

> **OBSERVAÇÃO IMPORTANTE:** Quem apaga ou desvia os logs esconde os próprios rastros. Por isso a configuração do Rsyslog, do Journald e do Logrotate passa a ser **auditada** (AuditD informa **quem** alterou) e **verificada** (AIDE informa **o que** mudou). Execute esta seção **depois** da seção 07: o AuditD não carrega uma regra de um diretório que não existe, e o diretório `/etc/systemd/journald.conf.d/` é criado na seção 07.

```bash
#atualizando o arquivo de regras do AuditD do Github (nova seção 11 - Syslog)
#opção do comando wget: -v (verbose), -O (output file)
#mais informações acesse a documentação oficial em: https://linux.die.net/man/1/wget
sudo wget -v -O /etc/audit/rules.d/50-srvvaamonde.rules https://raw.githubusercontent.com/vaamonde/ubuntu-2604/main/conf/50-srvvaamonde.rules
```
```bash
#verificando se as regras do AuditD mudaram e precisam ser carregadas
#opção do comando augenrules: --check (test if rules have changed and need updating without overwriting audit.rules)
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man8/augenrules.8.html
sudo augenrules --check
```
```bash
#carregando as regras do AuditD no Ubuntu Server
#opção do comando augenrules: --load (load old or newly built rules into the kernel)
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man8/augenrules.8.html
sudo augenrules --load
```
```bash
#verificando as regras de auditoria da configuração de logs carregadas no Ubuntu Server
#opção do comando auditctl: -l (List all rules 1 per line)
#opção do redirecionador | (piper): Conecta a saída padrão com a entrada padrão de outro comando
#mais informações acesse a documentação oficial em: https://linux.die.net/man/8/auditctl
sudo auditctl -l | grep -E 'rsyslog|journald|logrotate'
```
```bash
#atualizando o arquivo de configuração do AIDE do Github (nova seção 11 - Syslog)
#opção do comando wget: -v (verbose), -O (output file)
#mais informações acesse a documentação oficial em: https://linux.die.net/man/1/wget
sudo wget -v -O /etc/aide/aide.conf https://raw.githubusercontent.com/vaamonde/ubuntu-2604/main/conf/aide.conf
```
```bash
#verificando erros de sintaxe no arquivo de configuração do AIDE
#opção do comando aide: --config-check (Stops after reading in the configuration file. Any errors will be reported)
#mais informações acesse a documentação oficial em: https://manpages.ubuntu.com/manpages/resolute/man1/aide.1.html
sudo aide --config /etc/aide/aide.conf --config-check
```
```bash
#verificando as alterações encontradas pelo AIDE (esperado: os arquivos novos de configuração de logs)
#opção do comando aide: --config (Read configuration from file), --check (Check the database for inconsistencies)
#mais informações acesse a documentação oficial em: https://manpages.ubuntu.com/manpages/resolute/man1/aide.1.html
sudo aide --config /etc/aide/aide.conf --check
```
```bash
#atualizando a base de dados do AIDE com o novo estado do servidor (após revisar o relatório acima)
#opção do comando aide: --config (Read configuration from file), --update (Check and update the database non-interactively)
#mais informações acesse a documentação oficial em: https://manpages.ubuntu.com/manpages/resolute/man1/aide.1.html
sudo aide --config /etc/aide/aide.conf --update
sudo cp -v /var/lib/aide/aide.db.new /var/lib/aide/aide.db
```
```bash
#testando a auditoria: alterando o arquivo de configuração do Journald e consultando quem alterou
#opção do comando ausearch: -i (Interpret numeric entities into text), -k (Search for an event based on the given key string)
#mais informações acesse a documentação oficial em: https://linux.die.net/man/8/ausearch
echo "# teste de auditoria" | sudo tee -a /etc/systemd/journald.conf.d/50-srvvaamonde.conf
sudo ausearch -i -k journaldd_changes
sudo sed -i '/# teste de auditoria/d' /etc/systemd/journald.conf.d/50-srvvaamonde.conf
```

> **OBSERVAÇÃO IMPORTANTE:** O **conteúdo** dos logs em `/var/log` **não é auditado** por regra de escrita do AuditD (geraria um volume enorme, pois o Rsyslog grava neles o tempo todo) nem lido pelo AIDE. O AIDE monitora somente o dono, o grupo e as permissões dos diretórios `/var/log`, `/var/log/audit` e `/var/log/aide`. Uma mudança de permissão nesses diretórios (por exemplo, `chmod 777 /var/log`) é um sinal clássico de tentativa de adulteração de logs.

## 09_ Testando o registro dos logs no Ubuntu Server
```bash
#acompanhando o arquivo de log de autenticação em tempo real (usar em outro terminal)
#opção do comando tail: -f (output appended data as the file grows)
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/tail.1.html
sudo tail -f /var/log/auth.log
```
```bash
#enviando uma mensagem de teste para a facility authpriv com prioridade notice
#opção do comando logger: -p (priority, facility.level), -t (tag)
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/logger.1.html
logger -p authpriv.notice -t TESTE-SYSLOG "Teste de hardening do Syslog - authpriv"
```
```bash
#consultando a mensagem de teste no arquivo de log e no journal
#opção do comando grep: -i (ignore case)
#opção do comando journalctl: -t (show entries with the specified syslog identifier), -n (number of journal entries to show)
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/grep.1.html
#mais informações acesse a documentação oficial em: https://www.man7.org/linux/man-pages/man1/journalctl.1.html
sudo grep -i 'TESTE-SYSLOG' /var/log/auth.log
sudo journalctl -t TESTE-SYSLOG -n 5 --no-pager
```
```bash
#enviando uma mensagem de teste para a facility user (deve aparecer em /var/log/syslog)
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/logger.1.html
logger -p user.info -t TESTE-SYSLOG "Teste de hardening do Syslog - user"
sudo grep -i 'TESTE-SYSLOG' /var/log/syslog
```
```bash
#verificando a sintaxe da configuração do Rsyslog (depois de qualquer alteração)
#opção do comando rsyslogd: -N1 (check configuration validity and exit)
#mais informações acesse a documentação oficial em: https://manpages.ubuntu.com/manpages/resolute/man8/rsyslogd.8.html
sudo rsyslogd -N1
```
```bash
#reiniciando o serviço do Rsyslog depois de validar a configuração
#opção do comando systemctl: restart (Stop and then start one or more units)
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/systemctl.1.html
sudo systemctl restart rsyslog
```

## 10_ Verificando o acesso aos logs para o Ubuntu Log Auditor no Ubuntu Server

> **OBSERVAÇÃO IMPORTANTE:** O **Ubuntu Log Auditor** (último procedimento do curso) lê os arquivos de log dos serviços configurados e, por segurança, **não deve ser executado como `root`**. Ele deve usar um usuário dedicado com leitura somente do necessário, por isso o padrão `root:adm` com `0640` configurado nesse procedimento é a base: o grupo `adm` lê os logs de texto e o AuditD (`log_group = adm` no `auditd.conf`) também permite a leitura do `audit.log`.

| **📝 Log lido pelo Auditor** | **📁 Arquivo** | **🔐 Dono:Grupo esperado** | **🔎 Seção que ajusta** |
| :--------------------------- | :------------- | :------------------------- | :---------------------- |
| UFW | `/var/log/ufw.log` | `syslog:adm` `0640` | 04 |
| OpenSSH (auth) | `/var/log/auth.log` | `syslog:adm` `0640` | 04 |
| OpenSSH (syslog) | `/var/log/syslog` | `syslog:adm` `0640` | 04 |
| TCP Wrappers | `/var/log/deny.log` e `/var/log/allow-ssh.log` | `root:adm` `0640` | 05 e 06 |
| Fail2Ban | `/var/log/fail2ban.log` | `root:adm` `0640` | verificar abaixo |
| AuditD | `/var/log/audit/audit.log` | `root:adm` `0640` | `auditd.conf` |
| AIDE | `/var/log/aide/` | `root:adm` | verificar abaixo |

```bash
#verificando o dono, o grupo e as permissões de todos os logs lidos pelo Ubuntu Log Auditor
#opção do comando ls: -l (use a long listing format), -d (list directories themselves)
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/ls.1.html
sudo ls -l /var/log/ufw.log /var/log/auth.log /var/log/syslog /var/log/deny.log /var/log/allow-ssh.log /var/log/fail2ban.log /var/log/audit/audit.log
sudo ls -ld /var/log/audit /var/log/aide
sudo ls -l /var/log/aide/
```
```bash
#verificando o grupo configurado para o log do AuditD
#opção do comando grep: -n (line number), -E (extended regexp)
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/grep.1.html
sudo grep -nE '^(log_group|log_file)' /etc/audit/auditd.conf
```

> **OBSERVAÇÃO IMPORTANTE:** Se algum arquivo estiver com permissão diferente da tabela, ajuste com `chown` e `chmod` (como na seção 05) **ou** com uma ACL para o usuário do Auditor (`setfacl`), que será feito no procedimento do **Ubuntu Log Auditor**. Os logs de texto do Rsyslog e o `audit.log` são recriados a cada rotação: confirme as permissões novamente depois da primeira rotação semanal.

## 11_ Entendendo as Facilities e as Prioridades do Syslog no Ubuntu Server

| **Facility** | **Origem das mensagens** | **Onde aparece no Ubuntu** |
| :----------- | :----------------------- | :------------------------- |
| `kern` | Mensagens do kernel (inclui as do UFW). | `kern.log`, `ufw.log` |
| `user` | Mensagens de programas de usuário. | `syslog` |
| `daemon` | Serviços do sistema (daemons). | `syslog` |
| `auth` / `authpriv` | Autenticação e segurança (SSH, sudo, PAM, login). `authpriv` é a versão privada, para dados sensíveis. | `auth.log` |
| `syslog` | Mensagens do próprio Rsyslog. | `syslog` |
| `cron` | Agendador de tarefas. | `syslog` |
| `local0` a `local7` | Reservadas para aplicações personalizadas. | Definido pelo administrador |

| **Prioridade** | **Nome** | **Significado** |
| :------------- | :------- | :-------------- |
| 0 | `emerg` | Sistema inutilizável. |
| 1 | `alert` | Ação imediata necessária. |
| 2 | `crit` | Condição crítica. |
| 3 | `err` | Erro. |
| 4 | `warning` | Aviso. |
| 5 | `notice` | Condição normal, mas significativa. |
| 6 | `info` | Informação. |
| 7 | `debug` | Mensagem de depuração. |

> **OBSERVAÇÃO IMPORTANTE:** **Não habilite** a redução de mensagens repetidas do Rsyslog (`RepeatedMsgReduction`). Ela troca várias linhas iguais por "message repeated N times", e isso esconde a **quantidade real** de tentativas de login falhas que o Fail2Ban e o Ubuntu Log Auditor usam para detectar força bruta.

> **OBSERVAÇÃO IMPORTANTE:** Envio dos logs para um **servidor central** (Rsyslog remoto com TLS) é a proteção mais forte contra adulteração, pois o invasor não consegue apagar a cópia que está em outro servidor. Esse tópico exige um segundo servidor e fica para a continuação do curso.

> **OBSERVAÇÃO IMPORTANTE:** COMENTAR NO VÍDEO DE CONFIGURAÇÃO DO SYSLOG A SEGUINTE FRASE: *Configuração do Syslog On-Premises realizado com sucesso!!! Então #BoraParaPrática que #VavaAprova*
>
> COMPARTILHAR O SELO DO DESAFIO NAS SUAS REDES SOCIAIS DO LINKEDIN: `@Robson Vaamonde` E NO INSTAGRAM: `@procedimentoem` MARCANDO COM AS HASHTAGS ABAIXO E COPIANDO O CONTEÚDO ESTUDADO DESSA INSTALAÇÃO: 
>
> #boraparapratica #boraparaprática #vaamonde #robsonvaamonde #vavaaprova #ubuntu #ubuntuserver #ubuntuserver2604 #syslog #rsyslog #journald #syslogubuntu #syslogubuntuserver #syslogubuntuserver2604
>
> LINK DO SELO: https://github.com/vaamonde/ubuntu-2604/blob/main/selos/25-syslog.png

---

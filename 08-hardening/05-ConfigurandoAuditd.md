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
**Data de atualização:** `14/12/2026`<br>
**Versão:** `0.05`<br>

> __`Testado e homologado no GNU/Linux Ubuntu Server 26.04.x LTS`__

---

> **OBSERVAÇÃO IMPORTANTE:** COMENTAR NO VÍDEO DE CONFIGURAÇÃO DO AUDITD A SEGUINTE FRASE: *Configuração do AuditD On-Premises realizado com sucesso!!! Então #BoraParaPrática que #VavaAprova*
>
> COMPARTILHAR O SELO DO DESAFIO NAS SUAS REDES SOCIAIS DO LINKEDIN: `@Robson Vaamonde` E NO INSTAGRAM: `@procedimentoem` MARCANDO COM AS HASHTAGS ABAIXO E COPIANDO O CONTEÚDO ESTUDADO DESSA INSTALAÇÃO: 
>
> #boraparapratica #boraparaprática #vaamonde #robsonvaamonde #vavaaprova #ubuntu #ubuntuserver #ubuntuserver2604 #auditd #auditdubuntu #auditdubuntoserver #auditdubuntuserver2604
>
> LINK DO SELO: https://github.com/vaamonde/ubuntu-2604/blob/main/selos/23-auditd.png

---

Release Ubuntu Server 26.04: https://documentation.ubuntu.com/release-notes/26.04/<br>
Releases All Ubuntu Server: https://wiki.ubuntu.com/Releases<br>
Ciclo de Lançamento do Ubuntu Server: https://ubuntu.com/about/release-cycle<br>
Ubuntu Advantage for Infrastructure: https://ubuntu.com/advantage<br>

**Conteúdo estudado nessa configuração:**<br>
[#00_ Principais arquivos de configuração desse procedimento no Ubuntu Server](#00_-principais-arquivos-de-configuração-desse-procedimento-no-ubuntu-server)<br>
[#01_ Instalando o Auditd no Ubuntu Server](#01_-instalando-o-auditd-no-ubuntu-server)<br>
[#02_ Habilitando o Serviço do Auditd no Ubuntu Server](#02_-habilitando-o-serviço-do-auditd-no-ubuntu-server)<br>
[#03_ Verificando o Serviço do Auditd no Ubuntu Server](#03_-verificando-o-serviço-do-auditd-no-ubuntu-server)<br>
[#04_ Verificando a Versão do Auditd no Ubuntu Server](#04_-verificando-a-versão-do-auditd-no-ubuntu-server)<br>
[#05_ Atualizando os arquivos de configuração do Auditd no Ubuntu Server](#05_-atualizando-os-arquivos-de-configuração-do-auditd-no-ubuntu-server)<br>
[#06_ Editando os arquivos de configuração do serviço e regras do Auditd no Ubuntu Server](#06_-editando-os-arquivos-de-configuração-do-serviço-e-regras-do-auditd-no-ubuntu-server)<br>
[#07_ Reiniciando o serviço e aplicando as regras de auditoria do Auditd no Ubuntu Server](#07_-reiniciando-o-serviço-e-aplicando-as-regras-de-auditoria-do-auditd-no-ubuntu-server)<br>
[#08_ Consultando o arquivo de Log de Auditoria do Auditd no Ubuntu Server](#08_-consultando-o-arquivo-de-log-de-auditoria-do-auditd-no-ubuntu-server)<br>
[#09_ Gerando os relatórios do arquivo de Log de Auditoria do Auditd no Ubuntu Server](#09_-gerando-os-relatórios-do-arquivo-de-log-de-auditoria-do-auditd-no-ubuntu-server)<br>
[#10_ Testando as regras de Auditoria do Auditd no Ubuntu Server](#10_-testando-as-regras-de-auditoria-do-auditd-no-ubuntu-server)<br>
--

| **🔐 Tecnologia** | **📖 O que é?** | **🎯 Para que serve?** |
| :---------------- | :-------------- | :--------------------- |
| **AuditD** | Serviço de auditoria do Linux responsável por registrar eventos do sistema operacional. | Monitorar atividades, registrar eventos de segurança e permitir rastrear ações realizadas no servidor. |
| **Audit Rules** | Conjunto de regras que define quais eventos e operações devem ser monitorados. | Determinar quais arquivos, diretórios, chamadas de sistema e atividades serão auditados. |
| **Syscall** | Chamada de sistema utilizada por processos para solicitar serviços ao kernel Linux. | Permitir o monitoramento de operações realizadas pelos processos no sistema operacional. |
---

[![AuditD](http://img.youtube.com/vi//0.jpg)]( "AuditD")

Link da vídeo aula: 

## 00_ Principais arquivos de configuração desse procedimento no Ubuntu Server

| **📁 Diretório/Arquivo** | **📖 Descrição** |
| :----------------------- | :--------------- |
| 📂 **`/etc/audit/`** | Diretório principal de configuração do AuditD. Armazena arquivos de configuração, regras de auditoria e definições de plugins. |
| ⚙️ **`/etc/audit/auditd.conf`** | Arquivo principal de configuração do serviço AuditD. Define parâmetros como localização dos logs, tamanho máximo dos arquivos, política de rotação, espaço em disco e comportamento do serviço. |
| 🔌 **`/etc/audit/plugins.d/`** | Diretório que armazena as configurações dos plugins utilizados pelo sistema de auditoria para encaminhar ou processar eventos. |
| 📋 **`/etc/audit/rules.d/`** | Diretório destinado ao armazenamento dos arquivos de regras de auditoria. Permite organizar as regras em arquivos separados por finalidade ou categoria. |
| 📝 **`/etc/audit/rules.d/audit.rules`** | Arquivo de regras de auditoria personalizado, quando criado pelo administrador. Suas regras são processadas pelo `augenrules` para compor o conjunto carregado no sistema. |
| 🗄️ **`/var/log/audit/`** | Diretório destinado ao armazenamento dos registros de auditoria, incluindo o arquivo principal `audit.log`. |
| 🔄 **`/var/run/audit/`** | Diretório de execução utilizado para armazenar arquivos temporários e informações de estado do AuditD durante o funcionamento do sistema. Normalmente, seu conteúdo é recriado a cada inicialização. |
---

## 01_ Instalando o Auditd no Ubuntu Server
```bash
#atualizando as lista do Apt do sources.list no Ubuntu Server
#opção do comando apt: update (Resynchronize the package index files from their sources)
#mais informações acesse a documentação oficial em: https://manpages.ubuntu.com/manpages/resolute/man8/apt.8.html
sudo apt update
```
```bash
#instalando o AuditD e Plugins no Ubuntu Server
#opção do comando apt: install (install is followed by one or more package names)
#mais informações acesse a documentação oficial em: https://manpages.ubuntu.com/manpages/resolute/man8/apt.8.html
sudo apt install auditd audispd-plugins 
```

## 02_ Habilitando o Serviço do Auditd no Ubuntu Server
```bash
#habilitando o serviço do AuditD no Ubuntu Server
#opção do comando systemctl: daemon-reload (Reload the systemd manager configuration), 
#enable (Enable one or more units), start (Start (activate) one or more units)
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/systemctl.1.ht)
sudo systemctl daemon-reload
sudo systemctl enable auditd
sudo systemctl start auditd
```

## 03_ Verificando o Serviço do Auditd no Ubuntu Server
```bash
#verificando o serviço do AuditD no Ubuntu Server
#opções do comando systemctl: status (runtime status information), restart (Stop and then start
#one or more units), stop (Stop (deactivate) one or more units), start (Start (activate) one or
#more units)
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/systemctl.1.html
sudo systemctl status auditd
sudo systemctl restart auditd
sudo systemctl reload auditd
sudo systemctl stop auditd
sudo systemctl start auditd
```
```bash
#analisando os Log's e mensagens de erro do AuditD no Ubuntu Server
#opção do comando journalctl: -x (catalog), -e (pager-end), -u (unit)
#mais informações acesse a documentação oficial em: https://www.man7.org/linux/man-pages/man1/journalctl.1.html
sudo journalctl -xeu auditd
```

## 04_ Verificando a Versão do Auditd no Ubuntu Server

> **OBSERVAÇÃO IMPORTANTE:** Por que sempre é necessário verificar a versão do serviço de rede que você está implementando ou configurando no Servidor Ubuntu Server, devido as famosas falhas de segurança chamadas de: *CVE (Common Vulnerabilities and Exposures)*, com base na versão utilizada podemos pesquisar no site do **Ubuntu Security CVE Reports:** https://ubuntu.com/security/cves as falhas de segurança encontradas e corrigidas da versão do nosso aplicativo, o que ela afeta, se foi corrigida e como aplicar a correção.

```bash
#verificando as versões do Auditctl, Ausearch e Aureport
#opção do comandos auditctl, ausearch e aureport: -v (version)
#mais informações acesse a documentação oficial em: https://linux.die.net/man/8/auditctl
#mais informações acesse a documentação oficial em: https://linux.die.net/man/8/ausearch
#mais informações acesse a documentação oficial em: https://linux.die.net/man/8/aureport
sudo auditctl -v    #configuração das regras de auditoria do Auditd
sudo ausearch -v    #consultar eventos no log de auditoria do Auditd
sudo aureport -v    #gerar relatórios do sistema de auditoria do Auditd
```

## 05_ Atualizando os arquivos de configuração do Auditd no Ubuntu Server
```bash
#fazendo o backup do arquivo de configuração do serviço do Auditd no Ubuntu Server
#opção do comando cp: -v (verbose)
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/cp.1.html
sudo cp -v /etc/audit/auditd.conf /etc/audit/auditd.conf.old
```
```bash
#atualizando o arquivo de configuração do Auditd do Github
#opção do comando wget: -v (verbose), -O (output file)
#mais informações acesse a documentação oficial em: https://linux.die.net/man/1/wget
sudo wget -v -O /etc/audit/auditd.conf https://raw.githubusercontent.com/vaamonde/ubuntu-2604/main/conf/auditd.conf
```
```bash
#atualizando o arquivo de configuração das Regras do Auditd do Github
#opção do comando wget: -v (verbose), -O (output file)
#mais informações acesse a documentação oficial em: https://linux.die.net/man/1/wget
sudo wget -v -O /etc/audit/rules.d/50-srvvaamonde.rules https://raw.githubusercontent.com/vaamonde/ubuntu-2604/main/conf/50-srvvaamonde.rules
```

## 06_ Editando os arquivos de configuração do serviço e regras do Auditd no Ubuntu Server
```bash
#editar o arquivo de configuração do Auditd no Ubuntu Server
#mais informações acesse a documentação oficial em: https://linux.die.net/man/1/vi
sudo vim /etc/audit/auditd.conf
```
```bash
#habilitando o número de linhas do arquivo auditd.conf
ESC SHIFT :set number <Enter>
```
```bash
#entrando no modo de edição do editor de texto VIM
INSERT
```
```bash
#alterar a linha: 61 variável do: name = SEU.DOMÍNIO
name = SEU.DOMÍNIO
```
```bash
#salvar e sair do arquivo
ESC SHIFT :x <Enter>
```
```bash
#editar o arquivo de regras do Auditd no Ubuntu Server
#mais informações acesse a documentação oficial em: https://linux.die.net/man/1/vi
sudo vim /etc/audit/rules.d/50-srvvaamonde.rules
```
```bash
#habilitando o número de linhas do arquivo 50-srvvaamonde.rules
ESC SHIFT :set number <Enter>
```
```bash
#entrando no modo de edição do editor de texto VIM
INSERT
```
```bash
#adicionar mais regras de monitoramento seguindo o padrão a partir da linha: 170
# -a always,exit => adiciona uma regra na lista exit; registra eventos
#                   quando a chamada de sistema termina, se corresponder.
# -F arch=b64    => limita a regra às chamadas de sistema da arquitetura 64 bits.
# -F path=       => seleciona um arquivo/objeto específico.
# -F dir=        => seleciona uma árvore de diretórios.
# -F perm=       => operações: r=leitura, w=escrita, x=execução, a=atributos.
# -k             => chave textual para localizar eventos com ausearch.
#
# SOBRE perm=wa:
# w = operações de escrita/alteração no objeto monitorado.
# a = alterações de atributos, por exemplo chmod, chown e alterações de modo.
# Use somente as permissões necessárias. Acrescentar r ou x pode elevar
# significativamente o volume de eventos.
-a always,exit -F arch=ARQUITETURA -F path=DIRETÓRIO_OU_ARQUIVO  -F perm=PERMISSÃO -k CHAVE_DE_EVENTOS

```
```bash
#salvar e sair do arquivo
ESC SHIFT :x <Enter>
```
```bash
#verificando os arquivos de configuração do Auditd no Ubuntu Server
#opção do comando augenrules: --check (test if rules have changed and need updating without
#overwriting audit.rules)
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man8/augenrules.8.html
sudo augenrules --check
```
```bash
#carregando as regras do Auditd no Ubuntu Server
#opção do comando augenrules: --load (load old or newly built rules into the kernel)
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man8/augenrules.8.html
sudo augenrules --load
```

## 07_ Reiniciando o serviço e aplicando as regras de auditoria do Auditd no Ubuntu Server
```bash
#reiniciando o serviço do Auditd no Ubuntu Server
#opções do comando systemctl: status (runtime status information), restart (Stop and then 
#start one or more units)
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/systemctl.1.html)
sudo systemctl restart auditd
sudo systemctl status auditd
```
```bash
#verificando as regras de auditoria carregadas do Auditd no Ubuntu Server
#opção do comando auditctl: -l (List all rules 1 per line)
#mais informações acesse a documentação oficial em: https://linux.die.net/man/8/auditctl
sudo auditctl -l
```
```bash
#verificando o estado, backlog e eventos perdidos do Auditd no Ubuntu Server
#opção do comando auditctl: -s (Report the kernel's audit subsystem status.)
#mais informações acesse a documentação oficial em: https://linux.die.net/man/8/auditctl
sudo auditctl -s
```
```bash
#verificando o arquivo de mesclagem de regras do Auditd no Ubuntu Server
#opção do comando cat: -n (number line)
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/cat.1.html
sudo cat -n /etc/audit/audit.rules
```

## 08_ Consultando o arquivo de Log de Auditoria do Auditd no Ubuntu Server
```bash
#listando todo o conteúdo do arquivo de Log do Auditd no Ubuntu Server
#opção do comando cat: -n (number line)
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/cat.1.html
sudo cat -n /var/log/audit/audit.log
```

Entendendo a saída do comando: __`cat -n /var/log/audit/audit.log`__<br>
| **Campo** | **Exemplo** | **Descrição** |
| --------- | ----------- | ------------- |
| 🖥️ `node` | `srvvaamonde.pti.intra` | Identifica o nome do servidor onde o evento de auditoria foi registrado. |
| 🔎 `type` | `USER_END` | Identifica o tipo de evento. Indica o encerramento de uma sessão de usuário. |
| 📨 `msg` | `audit(1797257941.654:20999)` | Contém informações de identificação do evento de auditoria, incluindo horário e número sequencial. |
| 🕒 `audit timestamp` | `1797257941.654` | Representa o horário no formato Unix Timestamp, com precisão de milissegundos. |
| 🔢 `audit serial` | `20999` | Número sequencial que identifica o registro de auditoria. |
| ⚙️ `pid` | `85638` | Process ID: identifica o número do processo que gerou o evento. |
| 👤 `uid` | `0` | User ID: identifica o usuário associado à execução do processo. O valor `0` corresponde ao usuário `root`. |
| 👥 `auid` | `33` | Audit User ID: identifica o usuário original associado à sessão de auditoria. O valor `33` corresponde ao usuário `www-data`. |
| 🔐 `ses` | `2670` | Session ID: identificador da sessão de auditoria, utilizado para relacionar eventos da mesma sessão. |
| 🛡️ `subj` | `unconfined` | Identifica o contexto de segurança associado ao processo. Indica que o processo não está restrito por um perfil de confinamento do AppArmor. |
| 📝 `op` | `PAM:session_close` | Operação realizada pelo PAM (Pluggable Authentication Modules). Indica o encerramento de uma sessão. |
| 🔑 `grantors` | `pam_loginuid,pam_env,pam_env,pam_permit,pam_umask,pam_unix,pam_limits` | Lista os módulos PAM que participaram do processamento da sessão. |
| 👤 `acct` | `www-data` | Account: identifica o nome da conta de usuário relacionada à operação. |
| 📂 `exe` | `/usr/sbin/cron` | Caminho completo do executável responsável pela operação registrada. Nesse caso, o serviço `cron`. |
| 🌐 `hostname` | `?` | Nome do computador remoto associado à operação, quando disponível. O caractere `?` indica que a informação não foi fornecida. |
| 🌍 `addr` | `?` | Endereço IP de origem associado à operação, quando disponível. O caractere `?` indica ausência dessa informação. |
| 💻 `terminal` | `cron` | Identifica o terminal ou contexto de execução. Nesse caso, está associado ao serviço `cron`. |
| ✅ `res` | `success` | Resultado da operação. Indica que o encerramento da sessão foi realizado com sucesso. |
| 👑 `UID` | `root` | Nome do usuário correspondente ao UID que executou o processo. |
| 👥 `AUID` | `www-data` | Nome do usuário correspondente ao AUID, identificando a conta originalmente associada à sessão auditada. |
---

```bash
#pesquisando alterações no arquivo /etc/passwd do Auditd no Ubuntu Server
#opção do comando ausearch: -f (Search for an event based on the given filename)
#mais informações acesse a documentação oficial em: https://linux.die.net/man/8/ausearch
sudo ausearch -f /etc/passwd
```

Entendendo a saída do comando: __`ausearch -f /etc/passwd`__<br>
| **Campo** | **Exemplo** | **Descrição** |
| --------- | ----------- | ------------- |
| 🕒 `time` | `Sun Dec 13 16:37:41 2026` | Data e horário em que o evento de auditoria foi registrado. |
| 🖥️ `node` | `srvvaamonde.pti.intra` | Identifica o nome do servidor onde o evento de auditoria foi registrado. |
| 🔎 `type` | `PROCTITLE` | Identifica o tipo de evento. Registra a linha de comando utilizada para executar o processo. |
| 📝 `proctitle` | `77686F002D71` | Linha de comando codificada em hexadecimal. Ao decodificar, corresponde a `who -q`, comando que exibe informações resumidas sobre usuários conectados. |
| 📂 `type` | `PATH` | Identifica um registro relacionado a um arquivo ou caminho acessado durante a operação. |
| 📄 `item` | `0` | Número sequencial do item de arquivo associado ao evento. |
| 📁 `name` | `/etc/passwd` | Caminho do arquivo envolvido na operação. O arquivo `/etc/passwd` armazena informações das contas de usuários locais. |
| 🔢 `inode` | `134139` | Número do inode que identifica o arquivo no sistema de arquivos. |
| 💽 `dev` | `fc:00` | Identifica o dispositivo de armazenamento onde o arquivo está localizado. |
| 🔐 `mode` | `0100644` | Permissões e tipo do arquivo em formato octal. `010` indica arquivo regular e `0644` representa as permissões de leitura e escrita do proprietário e leitura para grupo e outros. |
| 👑 `ouid` | `0` | Owner User ID: UID do proprietário do arquivo. O valor `0` corresponde ao usuário `root`. |
| 👥 `ogid` | `0` | Owner Group ID: GID do grupo proprietário do arquivo. O valor `0` corresponde ao grupo `root`. |
| 💽 `rdev` | `00:00` | Dispositivo especial associado ao arquivo. Para arquivos regulares, normalmente não possui significado operacional. |
| 🔎 `nametype` | `NORMAL` | Identifica a classificação do caminho do arquivo no evento. `NORMAL` indica uma referência normal ao arquivo. |
| 🛡️ `cap_fp` | `0` | Máscara de capacidades de arquivo herdadas pelo processo, relacionada às capabilities do Linux. |
| 🛡️ `cap_fi` | `0` | Máscara de capacidades de arquivo permitidas. |
| 🛡️ `cap_fe` | `0` | Indica a configuração de capacidades efetivas do arquivo. |
| 🛡️ `cap_fver` | `0` | Versão das informações de capabilities associadas ao arquivo. |
| 🛡️ `cap_frootid` | `0` | Identificador do usuário root associado às capabilities do arquivo. |
| 📂 `type` | `CWD` | Identifica o diretório de trabalho atual (Current Working Directory) do processo no momento da operação. |
| 📁 `cwd` | `/` | Diretório de trabalho atual do processo. Nesse caso, corresponde ao diretório raiz do sistema. |
| ⚙️ `type` | `SYSCALL` | Identifica um evento relacionado à execução de uma chamada de sistema (System Call) do Linux. |
| 🏗️ `arch` | `c000003e` | Identifica a arquitetura utilizada na chamada de sistema. O valor `c000003e` corresponde à arquitetura x86-64. |
| 🔢 `syscall` | `257` | Número da chamada de sistema executada. Na arquitetura x86-64, o número `257` corresponde a `openat`, utilizado para abrir arquivos relativamente a um diretório. |
| ❌ `success` | `no` | Indica se a chamada de sistema foi executada com sucesso. `no` significa que a operação falhou. |
| 🚫 `exit` | `-13` | Código de retorno da chamada de sistema. O valor `-13` corresponde a `EACCES` (Permission denied), indicando acesso negado. |
| ⚙️ `a0` | `ffffff9c` | Primeiro argumento da chamada de sistema. Corresponde a `AT_FDCWD`, indicando que a operação utiliza o diretório de trabalho atual como referência. |
| 📌 `a1` | `75a0c61df607` | Segundo argumento da chamada de sistema. Representa o endereço de memória da string que contém o caminho do arquivo solicitado. |
| 🔐 `a2` | `80000` | Terceiro argumento da chamada de sistema. Representa as flags utilizadas na abertura do arquivo. O valor `0x80000` corresponde a `O_CLOEXEC`. |
| ⚙️ `a3` | `0` | Quarto argumento da chamada de sistema. Nesse caso, não foi informado um modo adicional de permissões. |
| 📄 `items` | `1` | Quantidade de itens de caminho de arquivo associados à chamada de sistema. |
| 👨‍👦 `ppid` | `52155` | Parent Process ID: identifica o PID do processo pai que iniciou o processo atual. |
| ⚙️ `pid` | `52156` | Process ID: identifica o número do processo que realizou a chamada de sistema. |
| 👤 `auid` | `0` | Audit User ID: identifica o usuário original associado à atividade auditada. O valor `0` corresponde ao usuário `root`. |
| 👤 `uid` | `0` | User ID: identifica o UID do usuário associado ao processo. |
| 👥 `gid` | `0` | Group ID: identifica o GID do grupo associado ao processo. |
| 👑 `euid` | `0` | Effective User ID: identifica o UID efetivo utilizado para verificar permissões de acesso. |
| 👑 `suid` | `0` | Saved Set User ID: identifica o UID salvo do processo. |
| 👑 `fsuid` | `0` | Filesystem User ID: identifica o UID utilizado nas verificações de permissões do sistema de arquivos. |
| 👥 `egid` | `0` | Effective Group ID: identifica o GID efetivo utilizado nas verificações de permissões. |
| 👥 `sgid` | `0` | Saved Set Group ID: identifica o GID salvo do processo. |
| 👥 `fsgid` | `0` | Filesystem Group ID: identifica o GID utilizado nas verificações de permissões do sistema de arquivos. |
| 💻 `tty` | `pts3` | Identifica o terminal associado ao processo. `pts3` representa um terminal virtual. |
| 🔐 `ses` | `1487` | Session ID: identificador da sessão de auditoria à qual o evento pertence. |
| ⚙️ `comm` | `who` | Nome do comando ou processo que executou a operação. |
| 📂 `exe` | `/usr/lib/cargo/bin/coreutils/who` | Caminho completo do executável responsável pela operação. |
| 🛡️ `subj` | `who` | Identifica o contexto de segurança do processo associado ao AppArmor. |
| 🔑 `key` | `(null)` | Identifica a chave de auditoria associada à regra que gerou o evento. `(null)` indica que nenhuma chave foi informada. |
| 🛡️ `type` | `AVC` | Identifica um evento de controle de acesso do Linux Security Module (LSM), neste caso relacionado ao AppArmor. |
| 🚫 `apparmor` | `DENIED` | Indica que o AppArmor negou a operação solicitada pelo processo. |
| 📝 `operation` | `open` | Operação solicitada pelo processo. Nesse caso, tentativa de abertura de um arquivo. |
| 📄 `class` | `file` | Classe do objeto protegido pelo AppArmor. Nesse caso, corresponde a um arquivo. |
| 🛡️ `profile` | `who` | Perfil do AppArmor aplicado ao processo que tentou acessar o arquivo. |
| 📁 `name` | `/etc/passwd` | Arquivo que o processo tentou acessar. |
| ⚙️ `pid` | `52156` | PID do processo que teve a operação negada pelo AppArmor. |
| 📌 `comm` | `who` | Nome do processo que solicitou o acesso ao arquivo. |
| 🔓 `requested_mask` | `r` | Permissão solicitada pelo processo. `r` representa leitura (read). |
| 🚫 `denied_mask` | `r` | Permissão de leitura que foi negada pelo AppArmor. |
| 👑 `fsuid` | `0` | UID utilizado nas verificações de permissões do sistema de arquivos. |
| 👤 `ouid` | `0` | UID do proprietário do arquivo acessado. Corresponde ao usuário `root`. |
---

```bash
#pesquisando alterações por chaves do Auditd no Ubuntu Server
#opção do comando ausearch: -i (Interpret numeric entities into text) -k (Search for an
#event based on the given key string)
#mais informações acesse a documentação oficial em: https://linux.die.net/man/8/ausearch
sudo ausearch -i -k passwd_changes
```

Entendendo a saída do comando: __`ausearch -i -k passwd_changes`__<br>
| **Campo** | **Exemplo** | **Descrição** |
| --------- | ----------- | ------------- |
| 🖥️ `node` | `srvvaamonde.pti.intra` | Identifica o nome do servidor onde o evento de auditoria foi registrado. |
| 🔎 `type` | `PROCTITLE` | Identifica o tipo de evento. Registra informações sobre a linha de comando utilizada para executar o processo. |
| 📨 `msg` | `audit(12/12/2026 17:11:29.840:47)` | Identifica o evento de auditoria, apresentando data, horário, milissegundos e número sequencial do registro. |
| 📝 `proctitle` | `/sbin/auditctl -R /etc/audit/audit.rules` | Identifica o comando completo utilizado para executar o processo. Nesse caso, o `auditctl` carregou regras de auditoria a partir do arquivo `/etc/audit/audit.rules`. |
| ⚙️ `type` | `SYSCALL` | Identifica um evento relacionado à execução de uma chamada de sistema (System Call) do Linux. |
| 🏗️ `arch` | `x86_64` | Identifica a arquitetura do sistema utilizada na chamada de sistema. Nesse caso, corresponde à arquitetura de 64 bits. |
| 🔢 `syscall` | `sendto` | Identifica a chamada de sistema utilizada para enviar dados por meio de um socket. |
| ✅ `success` | `yes` | Indica se a chamada de sistema foi executada com sucesso. `yes` significa que a operação foi realizada corretamente. |
| 📊 `exit` | `1084` | Código de retorno da chamada de sistema. Nesse caso, indica que foram enviados 1084 bytes. |
| ⚙️ `a0` | `0x3` | Primeiro argumento da chamada de sistema. Representa o descritor do socket utilizado na operação. |
| 📌 `a1` | `0x7ffd10976450` | Segundo argumento da chamada de sistema. Representa o endereço de memória dos dados que serão enviados. |
| 📏 `a2` | `0x43c` | Terceiro argumento da chamada de sistema. Representa o tamanho dos dados enviados. O valor hexadecimal `0x43c` corresponde a 1084 bytes. |
| ⚙️ `a3` | `0x0` | Quarto argumento da chamada de sistema. Nesse caso, indica ausência de flags adicionais. |
| 📄 `items` | `0` | Quantidade de registros de caminhos de arquivos associados à chamada de sistema. Nesse evento, não existem itens associados. |
| 👨‍👦 `ppid` | `1114` | Parent Process ID: identifica o PID do processo pai que iniciou o processo atual. |
| ⚙️ `pid` | `1179` | Process ID: identifica o número do processo que executou a chamada de sistema. |
| 👤 `auid` | `unset` | Audit User ID: identifica o usuário original associado à atividade auditada. `unset` indica que não existe um identificador de usuário de auditoria definido para esse processo. |
| 👤 `uid` | `root` | User ID: identifica o usuário associado à execução do processo. Nesse caso, `root`. |
| 👥 `gid` | `root` | Group ID: identifica o grupo associado à execução do processo. Nesse caso, `root`. |
| 👑 `euid` | `root` | Effective User ID: identifica o usuário efetivo utilizado nas verificações de permissões. |
| 👑 `suid` | `root` | Saved Set User ID: identifica o UID salvo do processo. |
| 👑 `fsuid` | `root` | Filesystem User ID: identifica o usuário utilizado nas verificações de permissões do sistema de arquivos. |
| 👥 `egid` | `root` | Effective Group ID: identifica o grupo efetivo utilizado nas verificações de permissões. |
| 👥 `sgid` | `root` | Saved Set Group ID: identifica o GID salvo do processo. |
| 👥 `fsgid` | `root` | Filesystem Group ID: identifica o grupo utilizado nas verificações de permissões do sistema de arquivos. |
| 💻 `tty` | `(none)` | Identifica o terminal associado ao processo. `(none)` indica que o processo não está associado a um terminal interativo. |
| 🔐 `ses` | `unset` | Session ID: identifica a sessão de auditoria. `unset` indica que não existe uma sessão de auditoria definida. |
| ⚙️ `comm` | `auditctl` | Nome do comando ou processo responsável pela operação registrada. |
| 📂 `exe` | `/usr/sbin/auditctl` | Caminho completo do executável responsável pela operação. |
| 🛡️ `subj` | `unconfined` | Identifica o contexto de segurança associado ao processo. Indica que não está restrito por um perfil de confinamento do AppArmor. |
| 🔑 `key` | `(null)` | Identifica a chave de auditoria associada ao evento. `(null)` indica que não foi informada uma chave nesse registro. |
| 🔎 `type` | `CONFIG_CHANGE` | Identifica uma alteração na configuração do subsistema de auditoria do Linux. |
| 📨 `msg` | `audit(12/12/2026 17:11:29.840:47)` | Identifica o evento de alteração de configuração, permitindo relacioná-lo aos demais registros com o mesmo número sequencial. |
| 👤 `auid` | `unset` | Identifica o usuário original associado à alteração. `unset` indica que não existe um AUID definido. |
| 🔐 `ses` | `unset` | Identifica a sessão de auditoria associada à alteração de configuração. |
| 🛡️ `subj` | `unconfined` | Identifica o contexto de segurança associado ao processo que realizou a alteração. |
| ⚙️ `op` | `add_rule` | Operação realizada no subsistema de auditoria. Indica que uma nova regra de auditoria foi adicionada. |
| 🔑 `key` | `passwd_changes` | Identifica a chave utilizada para classificar e localizar eventos relacionados às regras de auditoria de alterações de senhas e contas. |
| 📋 `list` | `exit` | Identifica a lista de regras de auditoria modificada. `exit` está relacionada à filtragem de eventos de chamadas de sistema conforme seu resultado. |
| ✅ `res` | `yes` | Resultado da alteração de configuração. `yes` indica que a inclusão da regra foi realizada com sucesso. |
---

```bash
#pesquisando eventos de autenticação e gestão de contas do Auditd no Ubuntu Server
#opção do comando ausearch: -i (Interpret numeric entities into text) -m (Search for an 
#event matching the given message type)
#mais informações acesse a documentação oficial em: https://linux.die.net/man/8/ausearch
sudo ausearch -i -m USER_LOGIN,USER_AUTH,USER_ACCT,USER_MGMT,ADD_USER,DEL_USER
```

Entendendo a saída do comando: __`ausearch -i -m USER_LOGIN,USER_AUTH,USER_ACCT,USER_MGMT,ADD_USER,DEL_USER`__<br>
| **Campo** | **Exemplo** | **Descrição** |
| --------- | ----------- | ------------- |
| 🖥️ `node` | `srvvaamonde.pti.intra` | Identifica o nome do computador ou servidor que gerou o evento de auditoria. |
| 🏷️ `type` | `USER_ACCT` | Identifica o tipo de evento. `USER_ACCT` representa uma verificação da conta do usuário durante o processo de autenticação. |
| 📅 `msg` | `audit(14/12/2026 11:31:23.492:21105)` | Contém a data, o horário, os milissegundos e o número sequencial do evento de auditoria. |
| 🔢 `pid` | `86273` | Identifica o número do processo (PID) responsável pela operação. |
| 👤 `uid` | `vaamonde` | Identifica o usuário que executou o processo no momento do evento. |
| 🔐 `auid` | `vaamonde` | Identifica o usuário original associado à sessão de login, também chamado de Audit User ID. |
| 🖥️ `ses` | `1220` | Identifica o número da sessão de auditoria associada à operação. |
| 🛡️ `subj` | `unconfined` | Identifica o contexto de segurança do processo. `unconfined` indica que não há uma restrição de perfil de segurança identificada nesse campo. |
| ⚙️ `msg` | `op=PAM:accounting` | Identifica a operação realizada pelo PAM (Pluggable Authentication Modules). `accounting` corresponde à etapa de verificação das condições da conta do usuário. |
| 🔑 `grantors` | `pam_permit` | Identifica o módulo PAM que autorizou a operação. `pam_permit` permite o acesso nessa etapa da pilha PAM. |
| 👤 `acct` | `vaamonde` | Identifica a conta de usuário que está sendo verificada pelo PAM. |
| 📂 `exe` | `/usr/lib/cargo/bin/sudo` | Apresenta o caminho completo do executável responsável pela operação. Nesse caso, o comando `sudo`. |
| 🌐 `hostname` | `srvvaamonde.pti.intra` | Identifica o nome do computador associado à operação. |
| 🌍 `addr` | `?` | Endereço de origem da conexão. O caractere `?` indica que não foi informado um endereço nesse evento. |
| 🖥️ `terminal` | `/dev/pts/2` | Identifica o terminal virtual utilizado pelo usuário durante a operação. |
| ✅ `res` | `success` | Apresenta o resultado da operação. `success` indica que a verificação da conta foi concluída com sucesso. |
---

```bash
#pesquisando eventos do dia do Auditd no Ubuntu Server
#opção do comando ausearch: -i (Interpret numeric entities into text) -k (Search for an
#event based on the given key string), -ts (Search for events with time stamps equal to
#or after the given end time)
#mais informações acesse a documentação oficial em: https://linux.die.net/man/8/ausearch
sudo ausearch -i -k sshd_config_changes -ts today
```

Entendendo a saída do comando: __`ausearch -i -k sshd_config_changes -ts today`__<br>
| **Campo** | **Exemplo** | **Descrição** |
| --------- | ----------- | ------------- |
| 🖥️ `node` | `srvvaamonde.pti.intra` | Identifica o nome do computador ou servidor que gerou o evento de auditoria. |
| 🏷️ `type` | `PROCTITLE` | Identifica o tipo de registro. `PROCTITLE` apresenta a linha de comando utilizada para iniciar o processo. |
| ⚙️ `msg` | `audit(14/12/2026 11:37:02.193:21161)` | Contém a data, o horário, os milissegundos e o número sequencial do evento de auditoria. |
| 💻 `proctitle` | `vim /etc/ssh/sshd_config` | Apresenta o comando executado. Nesse caso, o editor `vim` foi iniciado para trabalhar com o arquivo de configuração do SSH. |
| 🏷️ `type` | `PATH` | Identifica o registro que contém informações sobre o arquivo ou objeto envolvido na operação. |
| 🔢 `item` | `0` | Número de identificação do objeto dentro do evento de auditoria. |
| 📂 `name` | `/etc/ssh/sshd_config` | Caminho completo do arquivo envolvido na operação. É o arquivo principal de configuração do servidor OpenSSH. |
| 🔢 `inode` | `134182` | Número do inode que identifica o arquivo no sistema de arquivos. |
| 💾 `dev` | `fc:00` | Identifica o dispositivo de armazenamento no qual o arquivo está localizado. |
| 🔐 `mode` | `file,644` | Indica que o objeto é um arquivo regular (`file`) com permissões octais `644`: proprietário pode ler e escrever; grupo e outros podem somente ler. |
| 👤 `ouid` | `root` | Identifica o proprietário do arquivo: usuário `root`. |
| 👥 `ogid` | `root` | Identifica o grupo proprietário do arquivo: grupo `root`. |
| 🔧 `rdev` | `00:00` | Campo relacionado ao dispositivo especial, quando aplicável. Para este arquivo regular, não representa um dispositivo especial. |
| 📌 `nametype` | `NORMAL` | Indica que o caminho corresponde a um objeto normal identificado no evento. |
| 🛡️ `cap_fp` | `none` | Indica que não há informação de capacidade de arquivo registrada nesse campo. |
| 🛡️ `cap_fi` | `none` | Indica que não há informação de capacidade de arquivo registrada nesse campo. |
| 🛡️ `cap_fe` | `0` | Indica o valor do campo relacionado às capacidades estendidas do arquivo. |
| 🛡️ `cap_fver` | `0` | Indica a versão do formato de capacidades do arquivo. |
| 🛡️ `cap_frootid` | `0` | Identificador associado ao conjunto de capacidades do arquivo. |
| 🏷️ `type` | `CWD` | Identifica o registro que informa o diretório de trabalho atual do processo. |
| 📁 `cwd` | `/home/vaamonde` | Diretório no qual o processo estava trabalhando quando ocorreu a operação. |
| 🏷️ `type` | `SYSCALL` | Identifica o registro que apresenta informações sobre a chamada ao sistema executada pelo processo. |
| 🏛️ `arch` | `x86_64` | Identifica a arquitetura de 64 bits utilizada pelo sistema. |
| ⚙️ `syscall` | `setxattr` | Chamada ao sistema utilizada para definir ou modificar um atributo estendido (Extended Attribute) de um arquivo. |
| ✅ `success` | `yes` | Indica que a chamada ao sistema foi concluída com sucesso. |
| 🔢 `exit` | `0` | Código de retorno da chamada ao sistema. O valor `0` indica sucesso. |
| 🔢 `a0` | `0x5b7cfb4793d0` | Primeiro argumento da chamada ao sistema. Neste caso, contém um endereço de memória utilizado pelo processo. |
| 🔢 `a1` | `0x7c2015f80000` | Segundo argumento da chamada ao sistema. Contém outro endereço de memória utilizado na operação. |
| 🔢 `a2` | `0x5b7cfb4f1310` | Terceiro argumento da chamada ao sistema, também representado por um endereço de memória. |
| 🔢 `a3` | `0x1c` | Quarto argumento da chamada ao sistema, apresentado em hexadecimal. |
| 📄 `items` | `1` | Quantidade de objetos PATH associados ao evento. |
| 👨‍👦 `ppid` | `86424` | Identifica o PID do processo pai que iniciou o processo atual. |
| 🔢 `pid` | `86425` | Identifica o número do processo que executou a chamada ao sistema. |
| 🔐 `auid` | `vaamonde` | Identifica o usuário original associado à sessão de login, também chamado de Audit User ID. |
| 👤 `uid` | `root` | Identifica o usuário efetivo no contexto da identidade real do processo. |
| 👥 `gid` | `root` | Identifica o grupo principal do processo. |
| 👤 `euid` | `root` | Identifica o usuário efetivo utilizado para verificar as permissões de acesso. |
| 👤 `suid` | `root` | Identifica o Set User ID associado ao processo. |
| 👤 `fsuid` | `root` | Identifica o usuário utilizado nas verificações de permissões do sistema de arquivos. |
| 👥 `egid` | `root` | Identifica o grupo efetivo utilizado pelo processo. |
| 👥 `sgid` | `root` | Identifica o Set Group ID associado ao processo. |
| 👥 `fsgid` | `root` | Identifica o grupo utilizado nas verificações de permissões do sistema de arquivos. |
| 🖥️ `tty` | `pts3` | Identifica o terminal virtual utilizado pelo processo. |
| 🔢 `ses` | `1220` | Identifica o número da sessão de auditoria associada à operação. |
| ⚙️ `comm` | `vim` | Nome curto do comando ou processo que executou a operação. |
| 📂 `exe` | `/usr/bin/vim.basic` | Caminho completo do executável responsável pela operação. |
| 🛡️ `subj` | `unconfined` | Identifica o contexto de segurança do processo. |
| 🔑 `key` | `sshd_config_changes` | Chave definida na regra de auditoria para identificar e filtrar eventos relacionados a alterações na configuração do SSH. |
---

## 09_ Gerando os relatórios do arquivo de Log de Auditoria do Auditd no Ubuntu Server
```bash
#gerando o relatório de sumário do Auditd no Ubuntu Server
#mais informações acesse a documentação oficial em: https://linux.die.net/man/8/aureport
sudo aureport
```

Entendendo a saída do comando: __`aureport`__<br>
| **Campo** | **Exemplo** | **Descrição** |
| --------- | ----------- | ------------- |
| 📅 `Range of time in logs` | `03/12/2026 09:19:26.398 - 14/12/2026 11:40:14.221` | Intervalo de tempo abrangido pelos registros de auditoria disponíveis no relatório. |
| 📅 `Selected time for report` | `03/12/2026 09:19:26 - 14/12/2026 11:40:14.221` | Intervalo de tempo efetivamente selecionado para a geração do relatório. |
| ⚙️ `Number of changes in configuration` | `486` | Quantidade de eventos relacionados a alterações na configuração do sistema. |
| 👥 `Number of changes to accounts, groups, or roles` | `8` | Quantidade de eventos relacionados a alterações em contas de usuários, grupos ou funções. |
| 🔑 `Number of logins` | `19` | Quantidade de eventos de login registrados. |
| ❌ `Number of failed logins` | `55` | Quantidade de tentativas de login que não foram bem-sucedidas. |
| 🔐 `Number of authentications` | `46` | Quantidade de eventos de autenticação registrados. |
| ❌ `Number of failed authentications` | `3` | Quantidade de eventos de autenticação que falharam. |
| 👤 `Number of users` | `4` | Quantidade de usuários distintos identificados nos registros de auditoria. |
| 🖥️ `Number of terminals` | `20` | Quantidade de terminais distintos identificados nos eventos. |
| 🌐 `Number of host names` | `6` | Quantidade de nomes de computadores ou hosts identificados nos registros. |
| ⚙️ `Number of executables` | `28` | Quantidade de executáveis distintos identificados nos eventos de auditoria. |
| 💻 `Number of commands` | `26` | Quantidade de comandos distintos identificados nos registros. |
| 📂 `Number of files` | `69` | Quantidade de arquivos distintos identificados nos eventos de auditoria. |
| 🛡️ `Number of AVC's` | `1162` | Quantidade de eventos AVC (*Access Vector Cache*), relacionados principalmente a decisões de controle de acesso do SELinux ou registros de negação de acesso do AppArmor, conforme o sistema utilizado. |
| 🔒 `Number of MAC events` | `0` | Quantidade de eventos relacionados ao controle de acesso obrigatório (*Mandatory Access Control*), contabilizados nessa categoria pelo relatório. |
| ⚠️ `Number of failed syscalls` | `201` | Quantidade de chamadas ao sistema que retornaram falha. Podem indicar operações negadas, arquivos inexistentes, permissões insuficientes ou outros erros. |
| 🚨 `Number of anomaly events` | `3` | Quantidade de eventos classificados como anomalias pelo sistema de auditoria. |
| 📢 `Number of responses to anomaly events` | `0` | Quantidade de respostas registradas para eventos de anomalia. |
| 🔐 `Number of crypto events` | `0` | Quantidade de eventos relacionados a operações criptográficas. |
| 🧾 `Number of integrity events` | `0` | Quantidade de eventos relacionados à integridade de arquivos ou objetos monitorados. |
| 🖥️ `Number of virt events` | `0` | Quantidade de eventos relacionados à virtualização. |
| 🔑 `Number of keys` | `28` | Quantidade de chaves de auditoria distintas utilizadas para identificar ou classificar eventos. |
| 🔢 `Number of process IDs` | `9504` | Quantidade de identificadores de processos (PID) distintos encontrados nos registros. |
| 📊 `Number of events` | `39549` | Quantidade total de eventos de auditoria contabilizados no relatório. |
---

```bash
#gerando o relatório de modificações de contas no Auditd no Ubuntu Server
#opção do comando aureport: -m (Report about account modifications)
#mais informações acesse a documentação oficial em: https://linux.die.net/man/8/aureport
sudo aureport -m 
```

Entendendo a saída do comando: __`aureport -m`__<br>
| **Campo** | **Exemplo** | **Descrição** |
| --------- | ----------- | ------------- |
| 🔢 `#` | `1` | Número sequencial utilizado para identificar cada linha do relatório. |
| 📅 `date` | `09/12/2026` | Data em que ocorreu a operação de gerenciamento da conta. |
| 🕒 `time` | `12:28:09` | Horário em que ocorreu o evento de auditoria. |
| 👤 `auid` | `1000` | Identificador numérico do usuário original associado à sessão que iniciou a operação. O valor `1000` normalmente corresponde ao primeiro usuário comum criado no sistema, mas é necessário consultar o cadastro local para confirmar sua identidade. |
| 🌐 `addr` | `srvvaamonde.pti.intra` | Identifica o host associado ao evento de auditoria. Nesse relatório, apresenta o nome do servidor. |
| 🖥️ `term` | `pts/1` | Identifica o terminal virtual utilizado durante a operação. |
| ⚙️ `exe` | `/usr/sbin/useradd` | Caminho do executável responsável pela operação. Pode identificar ferramentas como `useradd`, `groupadd`, `usermod` ou `systemd-sysusers`. |
| 👤 `acct` | `postfix` | Identifica a conta de usuário relacionada à operação, quando essa informação está disponível. O caractere `?` indica que o relatório não apresentou uma conta identificada nesse campo. |
| ✅ `success` | `yes` | Indica se a operação foi concluída com sucesso. `yes` representa sucesso e `no` representa falha. |
| 🔢 `event` | `2011` | Número identificador do evento de auditoria. Permite localizar os registros correspondentes com ferramentas como `ausearch`. |
---

```bash
#gerando o relatório de autenticação de contas no Auditd no Ubuntu Server
#opção do comando aureport: -au (Report about authentication attempts)
#mais informações acesse a documentação oficial em: https://linux.die.net/man/8/aureport
sudo aureport -au
```

Entendendo a saída do comando: __`aureport -au`__<br>
| **Campo** | **Exemplo** | **Descrição** |
| --------- | ----------- | ------------- |
| 🔢 `#` | `1` | Número sequencial utilizado para identificar cada linha do relatório. |
| 📅 `date` | `03/12/2026` | Data em que ocorreu a tentativa de autenticação. |
| 🕒 `time` | `10:06:33` | Horário em que ocorreu o evento de autenticação. |
| 👤 `acct` | `vaamonde` | Nome da conta de usuário envolvida na operação de autenticação. |
| 🌐 `host` | `srvvaamonde.pti.intra` | Identifica o computador ou endereço de origem associado ao evento. Pode apresentar um nome de host ou um endereço IP. |
| 🖥️ `term` | `/dev/pts/0` | Identifica o terminal utilizado na operação. Em conexões SSH, pode apresentar o tipo de terminal ou serviço, como `ssh`. |
| ⚙️ `exe` | `/usr/lib/cargo/bin/sudo` | Caminho do executável responsável pela operação de autenticação. |
| ✅ `success` | `yes` | Indica se a operação de autenticação foi bem-sucedida. `yes` representa sucesso e `no` representa falha. |
| 🔢 `event` | `781` | Número identificador do evento de auditoria. Permite localizar os registros correspondentes utilizando o comando `ausearch`. |
---

## 10_ Testando as regras de Auditoria do Auditd no Ubuntu Server
```bash
#monitoramento em tempo real de arquivo de log do Auditd no Ubuntu Server
#opção do comando tail: -f (output appended data as the file grows)
#opção do comando cat: -n (number all output lines)
#opção do redirecionador | (piper): Conecta a saída padrão com a entrada padrão de outro comando
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/tail.1.html
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/cat.1.html
sudo tail -f /var/log/audit/audit.log | cat -n
```
```bash
#autenticando remotamente via ssh no Ubuntu Server
#mais informações acesse a documentação oficial em: https://linux.die.net/man/1/ssh
ssh SEU_USUÁRIO_REMOTO@ENDEREÇO_IPV4_SERVIDOR
```
```bash
#adicionando um novo usuário de teste no Ubuntu Server
#mais informações acesse a documentação oficial em: https://linux.die.net/man/8/useradd
sudo useradd teste01
```
```bash
#removendo o usuário de teste no Ubuntu Server
#mais informações acesse a documentação oficial em: https://linux.die.net/man/8/userdel
sudo userdel teste01
```
```bash
#pesquisando no arquivo de log ocorrências no arquivo /etc/passwd
#opção do comando ausearch: -f (Search for an event based on the given filename)
#opção do redirecionador | (piper): Conecta a saída padrão com a entrada padrão de outro comando
#mais informações acesse a documentação oficial em: https://linux.die.net/man/8/ausearch
#mais informações acesse a documentação oficial em: https://linux.die.net/man/1/grep
sudo ausearch -f /etc/passwd | grep passwd
```
```bash
#pesquisando no arquivo de log ocorrências no arquivo /etc/passwd
#opção do comando ausearch: -k (Search for an event based on the given key string)
#opção do redirecionador | (piper): Conecta a saída padrão com a entrada padrão de outro comando
#mais informações acesse a documentação oficial em: https://linux.die.net/man/8/ausearch
#mais informações acesse a documentação oficial em: https://linux.die.net/man/1/grep
sudo ausearch -k passwd_changes | grep passwd
```

> **OBSERVAÇÃO IMPORTANTE:** COMENTAR NO VÍDEO DE CONFIGURAÇÃO DO AUDITD A SEGUINTE FRASE: *Configuração do AuditD On-Premises realizado com sucesso!!! Então #BoraParaPrática que #VavaAprova*
>
> COMPARTILHAR O SELO DO DESAFIO NAS SUAS REDES SOCIAIS DO LINKEDIN: `@Robson Vaamonde` E NO INSTAGRAM: `@procedimentoem` MARCANDO COM AS HASHTAGS ABAIXO E COPIANDO O CONTEÚDO ESTUDADO DESSA INSTALAÇÃO: 
>
> #boraparapratica #boraparaprática #vaamonde #robsonvaamonde #vavaaprova #ubuntu #ubuntuserver #ubuntuserver2604 #auditd #auditdubuntu #auditdubuntoserver #auditdubuntuserver2604
>
> LINK DO SELO: https://github.com/vaamonde/ubuntu-2604/blob/main/selos/23-auditd.png

---

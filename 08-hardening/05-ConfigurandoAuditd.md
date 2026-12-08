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
**Data de atualização:** `07/12/2026`<br>
**Versão:** `0.04`<br>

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
[#11_ Entendo a saída do Log de Auditoria do Auditd no Ubuntu Server](#11_-entendo-a-saída-do-log-de-auditoria-do-auditd-no-ubuntu-server)<br>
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
#opção do comando augenrules: --check (test if rules have changed and need updating without overwriting audit.rules)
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
```bash
#pesquisando alterações no arquivo /etc/passwd do Auditd no Ubuntu Server
#opção do comando ausearch: -f (Search for an event based on the given filename)
#mais informações acesse a documentação oficial em: https://linux.die.net/man/8/ausearch
sudo ausearch -f /etc/passwd
```
```bash
#pesquisando alterações por chaves do Auditd no Ubuntu Server
#opção do comando ausearch: -i (Interpret numeric entities into text) -k (Search for an
#event based on the given key string)
#mais informações acesse a documentação oficial em: https://linux.die.net/man/8/ausearch
sudo ausearch -i -k passwd_changes
```
```bash
#pesquisando eventos de autenticação e gestão de contas do Auditd no Ubuntu Server
#opção do comando ausearch: -i (Interpret numeric entities into text) -m (Search for an 
#event matching the given message type)
#mais informações acesse a documentação oficial em: https://linux.die.net/man/8/ausearch
sudo ausearch -i -m USER_LOGIN,USER_AUTH,USER_ACCT,USER_MGMT,ADD_USER,DEL_USER
```
```bash
#pesquisando eventos do dia do Auditd no Ubuntu Server
#opção do comando ausearch: -i (Interpret numeric entities into text) -k (Search for an
#event based on the given key string), -ts (Search for events with time stamps equal to
#or after the given end time)
#mais informações acesse a documentação oficial em: https://linux.die.net/man/8/ausearch
sudo ausearch -i -k sshd_config_changes -ts today
```

## 09_ Gerando os relatórios do arquivo de Log de Auditoria do Auditd no Ubuntu Server
```bash
#gerando o relatório de sumário do Auditd no Ubuntu Server
#mais informações acesse a documentação oficial em: https://linux.die.net/man/8/aureport
sudo aureport
```
```bash
#gerando o relatório de modificações de contas no Auditd no Ubuntu Server
#opção do comando aureport: -m (Report about account modifications)
#mais informações acesse a documentação oficial em: https://linux.die.net/man/8/aureport
sudo aureport -m 
```
```bash
#gerando o relatório de autenticação de contas no Auditd no Ubuntu Server
#opção do comando aureport: -au (Report about authentication attempts)
#mais informações acesse a documentação oficial em: https://linux.die.net/man/8/aureport
sudo aureport -au
```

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

## 11_ Entendo a saída do Log de Auditoria do Auditd no Ubuntu Server

| **Campo**          | **Exemplo**                 | **Descrição**                                                             |
| ------------------ | --------------------------- | ------------------------------------------------------------------------- |
| **node**           | `wsvaamonde.pti.intra`      | Nome do host ou nó onde ocorreu o evento.                                 |
| **type**           | `CRED_DISP`                 | Tipo de evento. (Ex: `CRED_DISP` = descarte de credenciais no PAM).       |
| **msg=audit(...)** | `audit(1759411325.608:449)` | Metadados do evento: **timestamp UNIX.epoch.segundos : ID do evento**.    |
| **pid**            | `2431`                      | PID do processo que gerou o evento.                                       |
| **uid**            | `1000`                      | UID real do usuário que executou o processo.                              |
| **auid**           | `1000`                      | UID do usuário autenticado na sessão (quem fez login originalmente).      |
| **ses**            | `1`                         | Número da sessão de login associada ao evento.                            |
| **subj**           | `unconfined`                | Contexto de segurança (SELinux/AppArmor). `unconfined` = sem restrições.  |
| **op**             | `PAM:setcred`               | Operação realizada pelo PAM (ex: set de credenciais).                     |
| **grantors**       | `pam_permit`                | Módulos PAM envolvidos na decisão de autenticação.                        |
| **acct**           | `"root"`                    | Conta alvo da operação (usuário em nome de quem o comando foi executado). |
| **exe**            | `"/usr/bin/sudo"`           | Caminho do executável que disparou o evento.                              |
| **hostname**       | `?`                         | Nome do host remoto (quando aplicável). `?` = não informado.              |
| **addr**           | `?`                         | Endereço IP remoto (quando aplicável). `?` = não informado.               |
| **terminal**       | `/dev/pts/0`                | Terminal ou sessão TTY de onde partiu o comando.                          |
| **res**            | `success`                   | Resultado da operação (`success` ou `failed`).                            |
| **UID**            | `"vaamonde"`                | Nome de usuário correspondente ao **uid**.                                |
| **AUID**           | `"vaamonde"`                | Nome de usuário correspondente ao **auid**.                               |


| **Campo**          | **Exemplo**                 | **Descrição**                                                                          |
| ------------------ | --------------------------- | -------------------------------------------------------------------------------------- |
| **node**           | `wsvaamonde.pti.intra`      | Host/nó onde ocorreu o evento.                                                         |
| **type**           | `PATH`                      | Indica que o evento refere-se a uma operação em caminho de arquivo.                    |
| **msg=audit(...)** | `audit(1759411301.064:415)` | Timestamp e ID do evento.                                                              |
| **item**           | `2`                         | Índice do item de caminho (pode ter múltiplos caminhos em um evento único).            |
| **name**           | `"/etc/passwd+"`            | Nome do arquivo/diretório envolvido no evento.                                         |
| **inode**          | `1574525`                   | Número do inode no filesystem (identificador único do arquivo).                        |
| **dev**            | `fd:00`                     | Identificador do dispositivo de bloco onde o arquivo reside.                           |
| **mode**           | `0100644`                   | Permissões e tipo de arquivo em notação octal (`-rw-r--r--`).                          |
| **ouid**           | `0`                         | UID do dono original do arquivo (0 = root).                                            |
| **ogid**           | `0`                         | GID do grupo original do arquivo (0 = root).                                           |
| **rdev**           | `00:00`                     | Dispositivo especial associado (apenas para char/block devices).                       |
| **nametype**       | `DELETE`                    | Tipo de operação realizada sobre o nome do arquivo (ex: `CREATE`, `DELETE`, `NORMAL`). |
| **cap_fp**         | `0`                         | File capability permitted set (bitmask de capacidades).                                |
| **cap_fi**         | `0`                         | File capability inheritable set.                                                       |
| **cap_fe**         | `0`                         | File capability effective set.                                                         |
| **cap_fver**       | `0`                         | Versão das capabilities do arquivo.                                                    |
| **cap_frootid**    | `0`                         | Root ID para capacidades herdadas.                                                     |
| **OUID**           | `"root"`                    | Nome do usuário dono do arquivo (mapeado do ouid).                                     |
| **OGID**           | `"root"`                    | Nome do grupo dono do arquivo (mapeado do ogid).                                       |


> **OBSERVAÇÃO IMPORTANTE:** COMENTAR NO VÍDEO DE CONFIGURAÇÃO DO AUDITD A SEGUINTE FRASE: *Configuração do AuditD On-Premises realizado com sucesso!!! Então #BoraParaPrática que #VavaAprova*
>
> COMPARTILHAR O SELO DO DESAFIO NAS SUAS REDES SOCIAIS DO LINKEDIN: `@Robson Vaamonde` E NO INSTAGRAM: `@procedimentoem` MARCANDO COM AS HASHTAGS ABAIXO E COPIANDO O CONTEÚDO ESTUDADO DESSA INSTALAÇÃO: 
>
> #boraparapratica #boraparaprática #vaamonde #robsonvaamonde #vavaaprova #ubuntu #ubuntuserver #ubuntuserver2604 #auditd #auditdubuntu #auditdubuntoserver #auditdubuntuserver2604
>
> LINK DO SELO: https://github.com/vaamonde/ubuntu-2604/blob/main/selos/23-auditd.png

---

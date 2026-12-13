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

**Data de criação:** `09/12/2026`<br>
**Data de atualização:** `13/12/2026`<br>
**Versão:** `0.02`<br>

> __`Testado e homologado no GNU/Linux Ubuntu Server 26.04.x LTS`__

---

> **OBSERVAÇÃO IMPORTANTE:** COMENTAR NO VÍDEO DE CONFIGURAÇÃO DO AIDE A SEGUINTE FRASE: *Configuração do AIDE On-Premises realizado com sucesso!!! Então #BoraParaPrática que #VavaAprova*
>
> COMPARTILHAR O SELO DO DESAFIO NAS SUAS REDES SOCIAIS DO LINKEDIN: `@Robson Vaamonde` E NO INSTAGRAM: `@procedimentoem` MARCANDO COM AS HASHTAGS ABAIXO E COPIANDO O CONTEÚDO ESTUDADO DESSA INSTALAÇÃO: 
>
> #boraparapratica #boraparaprática #vaamonde #robsonvaamonde #vavaaprova #ubuntu #ubuntuserver #ubuntuserver2604 #aide #aideubuntu #aideubuntuserver #aideubuntuserver2604
>
> LINK DO SELO: https://github.com/vaamonde/ubuntu-2604/blob/main/selos/24-aide.png

---

Release Ubuntu Server 26.04: https://documentation.ubuntu.com/release-notes/26.04/<br>
Releases All Ubuntu Server: https://wiki.ubuntu.com/Releases<br>
Ciclo de Lançamento do Ubuntu Server: https://ubuntu.com/about/release-cycle<br>
Ubuntu Advantage for Infrastructure: https://ubuntu.com/advantage<br>
Documentação do AIDE: https://aide.github.io/<br>
Guia de Integridade de Arquivos do Ubuntu: https://help.ubuntu.com/community/FileIntegrityAIDE<br>

**Conteúdo estudado nessa configuração:**<br>
[#00_ Principais arquivos de configuração desse procedimento no Ubuntu Server](#00_-principais-arquivos-de-configuração-desse-procedimento-no-ubuntu-server)<br>
[#01_ Instalando o AIDE no Ubuntu Server](#01_-instalando-o-aide-no-ubuntu-server)<br>
[#02_ Verificando a Versão do AIDE no Ubuntu Server](#02_-verificando-a-versão-do-aide-no-ubuntu-server)<br>
[#03_ Atualizando o arquivo de regras do AIDE no Ubuntu Server](#03_-atualizando-o-arquivo-de-regras-do-aide-no-ubuntu-server)<br>
[#04_ Editando o arquivo de regras do AIDE no Ubuntu Server](#04_-editando-o-arquivo-de-regras-do-aide-no-ubuntu-server)<br>
[#05_ Verificando a configuração do AIDE no Ubuntu Server](#05_-verificando-a-configuração-do-aide-no-ubuntu-server)<br>
[#06_ Inicializando a Base de Dados do AIDE no Ubuntu Server](#06_-inicializando-a-base-de-dados-do-aide-no-ubuntu-server)<br>
[#07_ Verificando a Integridade dos arquivos com o AIDE no Ubuntu Server](#07_-verificando-a-integridade-dos-arquivos-com-o-aide-no-ubuntu-server)<br>
[#08_ Testando a detecção de alterações do AIDE no Ubuntu Server](#08_-testando-a-detecção-de-alterações-do-aide-no-ubuntu-server)<br>
[#09_ Atualizando a Base de Dados do AIDE após alterações legítimas no Ubuntu Server](#09_-atualizando-a-base-de-dados-do-aide-após-alterações-legítimas-no-ubuntu-server)<br>
[#10_ Agendando a verificação diária do AIDE no Ubuntu Server](#10_-agendando-a-verificação-diária-do-aide-no-ubuntu-server)<br>
[#11_ Protegendo a Base de Dados do AIDE no Ubuntu Server](#11_-protegendo-a-base-de-dados-do-aide-no-ubuntu-server)<br>
[#12_ Entendendo a saída do relatório do AIDE no Ubuntu Server](#12_-entendendo-a-saída-do-relatório-do-aide-no-ubuntu-server)<br>
--

| **🔐 Tecnologia** | **📖 O que é?** | **🎯 Para que serve?** |
| :---------------- | :-------------- | :--------------------- |
| **AIDE** | *Advanced Intrusion Detection Environment*, sistema de verificação de integridade de arquivos (*File Integrity Monitoring*). | Detectar alterações não autorizadas em arquivos, diretórios e permissões comparando o estado atual com uma base de referência. |
| **Base de Dados (Baseline)** | Fotografia do estado dos arquivos monitorados, com hashes, permissões, donos e datas. | Servir de referência confiável para identificar o que foi adicionado, removido ou modificado. |
| **Hash (SHA-512)** | Resumo criptográfico de tamanho fixo calculado a partir do conteúdo do arquivo. | Identificar qualquer alteração no conteúdo, mesmo de um único byte. |

> **OBSERVAÇÃO IMPORTANTE:** O AIDE e o AuditD **se completam**. O AuditD (procedimento anterior) registra **quem** fez a ação, **quando** e com **qual comando**. O AIDE detecta **o que mudou** nos arquivos, mesmo que a alteração tenha sido feita sem passar por uma regra de auditoria. Na seção 08 desse procedimento vamos usar os dois juntos.

---

[![AIDE](http://img.youtube.com/vi//0.jpg)]( "AIDE")

Link da vídeo aula: 

## 00_ Principais arquivos de configuração desse procedimento no Ubuntu Server

| **📁 Diretório/Arquivo** | **📖 Descrição** |
| :----------------------- | :--------------- |
| 📂 **`/etc/aide/`** | Diretório principal de configuração do AIDE. |
| ⚙️ **`/etc/aide/aide.conf`** | Arquivo principal de configuração do AIDE. Define os grupos de atributos, os caminhos da base de dados e inclui os arquivos do diretório `aide.conf.d`. |
| 📋 **`/etc/aide/aide.conf.d/`** | Diretório de regras adicionais. Os arquivos são lidos em ordem alfabética e o nome só pode conter letras, números, `_` e `-` (sem extensão `.conf`). |
| 📝 **`/etc/aide/aide.conf.d/00_aide_srvvaamonde`** | Arquivo de regras personalizado desse procedimento, com os grupos `PTI_CRITICO` e `PTI_PERMISSOES` e a lista de arquivos monitorados. |
| 🛠️ **`/etc/default/aide`** | Arquivo de variáveis utilizado pela verificação diária automática (destino do e-mail do relatório e outras opções). |
| 🗄️ **`/var/lib/aide/`** | Diretório de armazenamento da base de dados do AIDE: `aide.db` (base em uso) e `aide.db.new` (base recém-gerada). |
| 📜 **`/var/log/aide/`** | Diretório de logs da inicialização e das verificações diárias do AIDE. |
---

## 01_ Instalando o AIDE no Ubuntu Server
```bash
#atualizando as lista do Apt do sources.list no Ubuntu Server
#opção do comando apt: update (Resynchronize the package index files from their sources)
#mais informações acesse a documentação oficial em: https://manpages.ubuntu.com/manpages/resolute/man8/apt.8.html
sudo apt update
```
```bash
#instalando o AIDE no Ubuntu Server
#opção do comando apt: install (install is followed by one or more package names)
#o pacote aide-common contém os scripts do Ubuntu: aideinit, aide.wrapper e a verificação diária
#mais informações acesse a documentação oficial em: https://manpages.ubuntu.com/manpages/resolute/man8/apt.8.html
sudo apt install aide aide-common
```

> **OBSERVAÇÃO IMPORTANTE:** Durante a instalação, dependendo dos pacotes recomendados, pode aparecer a tela de configuração de um servidor de e-mail (MTA), como o Postfix. Se aparecer, escolha a opção de uso local (*Local only*) ou *No configuration*, pois o objetivo é somente gerar o relatório no servidor.

## 02_ Verificando a Versão do AIDE no Ubuntu Server

> **OBSERVAÇÃO IMPORTANTE:** Por que sempre é necessário verificar a versão do serviço de rede que você está implementando ou configurando no Servidor Ubuntu Server, devido as famosas falhas de segurança chamadas de: *CVE (Common Vulnerabilities and Exposures)*, com base na versão utilizada podemos pesquisar no site do **Ubuntu Security CVE Reports:** https://ubuntu.com/security/cves as falhas de segurança encontradas e corrigidas da versão do nosso aplicativo, o que ela afeta, se foi corrigida e como aplicar a correção.

```bash
#verificando a versão do AIDE
#opção do comando aide: --version (Show version of AIDE and exit)
#mais informações acesse a documentação oficial em: https://manpages.ubuntu.com/manpages/resolute/man1/aide.1.html
sudo aide --version
```

## 03_ Atualizando o arquivo de regras do AIDE no Ubuntu Server
```bash
#fazendo o backup do arquivo de configuração principal do AIDE no Ubuntu Server
#opção do comando cp: -v (verbose)
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/cp.1.html
sudo cp -v /etc/aide/aide.conf /etc/aide/aide.conf.old
```
```bash
#atualizando o arquivo de regras do AIDE do Github no Ubuntu Server
#opção do comando wget: -v (verbose), -O (output file)
#mais informações acesse a documentação oficial em: https://linux.die.net/man/1/wget
sudo wget -v -O /etc/aide/aide.conf.d/00_aide_srvvaamonde https://raw.githubusercontent.com/vaamonde/ubuntu-2604/main/conf/00_aide_srvvaamonde
```

## 04_ Editando o arquivo de regras do AIDE no Ubuntu Server
```bash
#editar o arquivo de regras do AIDE no Ubuntu Server
#mais informações acesse a documentação oficial em: https://linux.die.net/man/1/vi
sudo vim /etc/aide/aide.conf.d/00_aide_srvvaamonde
```
```bash
#habilitando o número de linhas do arquivo 00_aide_srvvaamonde
ESC SHIFT :set number <Enter>
```
```bash
#entrando no modo de edição do editor de texto VIM
INSERT
```
```bash
#adicionar mais regras de monitoramento seguindo o padrão a partir do final do arquivo
# CAMINHO       => expressão regular que começa na raiz do sistema (/).
# GRUPO         => grupo de atributos que será verificado (PTI_CRITICO ou PTI_PERMISSOES).
# $             => final do nome do arquivo (evita combinar com arquivos de backup).
# !CAMINHO      => exclui o caminho do monitoramento.
# Use PTI_CRITICO para arquivos que quase nunca mudam e PTI_PERMISSOES para diretórios
# que recebem arquivos novos com frequência.
/DIRETÓRIO_OU_ARQUIVO    GRUPO_DE_ATRIBUTOS
```
```bash
#salvar e sair do arquivo
ESC SHIFT :x <Enter>
```

> **OBSERVAÇÃO IMPORTANTE:** O AIDE aplica a **primeira** regra que combinar com o caminho do arquivo. Por isso o arquivo foi nomeado com o prefixo `00_`, para ser lido antes das regras padrão do pacote. Sempre coloque as **exclusões** (`!`) antes das regras de monitoramento.

## 05_ Verificando a configuração do AIDE no Ubuntu Server
```bash
#verificando erros de sintaxe nos arquivos de configuração do AIDE
#opção do comando aide: --config-check (Stops after reading in the configuration file. Any errors will be reported)
#mais informações acesse a documentação oficial em: https://manpages.ubuntu.com/manpages/resolute/man1/aide.1.html
sudo aide --config /etc/aide/aide.conf --config-check
```
```bash
#verificando o conteúdo do diretório de regras do AIDE no Ubuntu Server
#opção do comando cat: -n (number line)
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/cat.1.html
sudo cat -n /etc/aide/aide.conf.d/00_aide_srvvaamonde
```

> **OBSERVAÇÃO IMPORTANTE:** Se o comando `aide --config-check` não retornar nenhuma mensagem de erro, a sintaxe está correta. Corrija qualquer erro **antes** de inicializar a base de dados.

## 06_ Inicializando a Base de Dados do AIDE no Ubuntu Server

> **OBSERVAÇÃO IMPORTANTE:** A inicialização da base de dados deve ser feita **logo após a instalação e o hardening do servidor**, quando o sistema está em um estado conhecido e confiável. Se a base for criada com o servidor já comprometido, o AIDE vai considerar as alterações maliciosas como normais. Esse procedimento pode demorar alguns minutos dependendo da quantidade de arquivos.

```bash
#inicializando a base de dados do AIDE no Ubuntu Server
#opção do comando aideinit: -y (do not ask for confirmation), -f (force: overwrite an existing database)
#mais informações acesse a documentação oficial em: https://manpages.ubuntu.com/manpages/resolute/man8/aideinit.8.html
sudo aideinit -y -f
```
```bash
#verificando os arquivos da base de dados do AIDE no Ubuntu Server
#opção do comando ls: -l (use a long listing format), -h (human-readable sizes)
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/ls.1.html
sudo ls -lh /var/lib/aide/
```
```bash
#copiando a base de dados recém-gerada para a base de dados em uso, caso exista somente o arquivo aide.db.new
#opção do comando cp: -v (verbose)
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/cp.1.html
sudo cp -v /var/lib/aide/aide.db.new /var/lib/aide/aide.db
```
```bash
#consultando o log da inicialização da base de dados do AIDE no Ubuntu Server
#opção do comando ls: -l (use a long listing format)
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/ls.1.html
sudo ls -l /var/log/aide/
```

## 07_ Verificando a Integridade dos arquivos com o AIDE no Ubuntu Server
```bash
#executando a verificação de integridade dos arquivos no Ubuntu Server
#opção do comando aide.wrapper: --config (Read configuration from file), --check (Check the database for inconsistencies)
#o aide.wrapper impede que dois processos do AIDE rodem ao mesmo tempo e corrompam a base de dados
#mais informações acesse a documentação oficial em: https://manpages.ubuntu.com/manpages/resolute/man1/aide.1.html
sudo aide.wrapper --config /etc/aide/aide.conf --check
```
```bash
#verificando o código de saída da última verificação do AIDE no Ubuntu Server
#opção do comando echo: $? (exit status of the last executed command)
#código 0 = nenhuma diferença, valores maiores que 0 = diferenças encontradas ou erro
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/echo.1.html
echo $?
```

## 08_ Testando a detecção de alterações do AIDE no Ubuntu Server
```bash
#monitoramento em tempo real do arquivo de log do AuditD no Ubuntu Server (usar em outro terminal)
#opção do comando tail: -f (output appended data as the file grows)
#opção do comando cat: -n (number all output lines)
#opção do redirecionador | (piper): Conecta a saída padrão com a entrada padrão de outro comando
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/tail.1.html
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/cat.1.html
sudo tail -f /var/log/audit/audit.log | cat -n
```
```bash
#criando um arquivo de teste dentro de um diretório monitorado pelo AIDE
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/touch.1.html
sudo touch /etc/ssh/teste-aide.conf
```
```bash
#alterando as permissões de um arquivo monitorado pelo AIDE
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/chmod.1.html
sudo chmod 666 /etc/hosts.allow
```
```bash
#alterando o conteúdo de um arquivo monitorado pelo AIDE (adicionando um comentário no final)
#opção do comando tee: -a (append to the given FILEs, do not overwrite)
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/tee.1.html
echo "# teste de integridade do AIDE" | sudo tee -a /etc/hosts.deny
```
```bash
#executando novamente a verificação de integridade dos arquivos no Ubuntu Server
#opção do comando aide.wrapper: --config (Read configuration from file), --check (Check the database for inconsistencies)
#mais informações acesse a documentação oficial em: https://manpages.ubuntu.com/manpages/resolute/man1/aide.1.html
sudo aide.wrapper --config /etc/aide/aide.conf --check
```

> **OBSERVAÇÃO IMPORTANTE:** O AIDE deve reportar: **1 arquivo adicionado** (`teste-aide.conf`), **1 arquivo com permissões alteradas** (`hosts.allow`) e **1 arquivo com conteúdo alterado** (`hosts.deny`). O AIDE diz **o que** mudou, mas não diz **quem** mudou. Para descobrir o autor, usamos o AuditD.

```bash
#correlacionando a alteração detectada pelo AIDE com o log do AuditD no Ubuntu Server
#opção do comando ausearch: -i (Interpret numeric entities into text), -f (Search for an event based on the given filename)
#mais informações acesse a documentação oficial em: https://linux.die.net/man/8/ausearch
sudo ausearch -i -f /etc/hosts.deny
```
```bash
#desfazendo as alterações de teste no Ubuntu Server
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/rm.1.html
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/chmod.1.html
sudo rm -v /etc/ssh/teste-aide.conf
sudo chmod 644 /etc/hosts.allow
sudo sed -i '/# teste de integridade do AIDE/d' /etc/hosts.deny
```

> **OBSERVAÇÃO IMPORTANTE:** Os arquivos `/etc/hosts.allow` e `/etc/hosts.deny` foram configurados no procedimento do TCP Wrappers. Se no seu servidor eles possuem outras permissões, ajuste o comando `chmod` para o valor original antes de testar. Confira com `ls -l /etc/hosts.allow`.

## 09_ Atualizando a Base de Dados do AIDE após alterações legítimas no Ubuntu Server

> **OBSERVAÇÃO IMPORTANTE:** Toda vez que você fizer uma alteração **legítima** nos arquivos monitorados (atualização de pacotes, nova regra de firewall, novo usuário, mudança no `sshd_config`), o AIDE vai reportar a diferença. Depois de **revisar o relatório e confirmar que as alterações são esperadas**, atualize a base de dados. Nunca atualize a base sem ler o relatório.

```bash
#atualizando a base de dados do AIDE com as alterações encontradas no Ubuntu Server
#opção do comando aide.wrapper: --config (Read configuration from file), --update (Check and update the database non-interactively)
#o comando gera o arquivo /var/lib/aide/aide.db.new com o novo estado dos arquivos
#mais informações acesse a documentação oficial em: https://manpages.ubuntu.com/manpages/resolute/man1/aide.1.html
sudo aide.wrapper --config /etc/aide/aide.conf --update
```
```bash
#substituindo a base de dados antiga pela nova no Ubuntu Server
#opção do comando cp: -v (verbose)
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/cp.1.html
sudo cp -v /var/lib/aide/aide.db.new /var/lib/aide/aide.db
```
```bash
#verificando novamente a integridade dos arquivos no Ubuntu Server
#opção do comando aide.wrapper: --config (Read configuration from file), --check (Check the database for inconsistencies)
#mais informações acesse a documentação oficial em: https://manpages.ubuntu.com/manpages/resolute/man1/aide.1.html
sudo aide.wrapper --config /etc/aide/aide.conf --check
```

## 10_ Agendando a verificação diária do AIDE no Ubuntu Server
```bash
#verificando o arquivo de variáveis da verificação diária do AIDE no Ubuntu Server
#opção do comando cat: -n (number line)
#nesse arquivo você configura, entre outras opções, o destino do e-mail do relatório (variável MAILTO)
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/cat.1.html
sudo cat -n /etc/default/aide
```
```bash
#verificando os agendamentos (timers) do AIDE no Ubuntu Server
#opção do comando systemctl: list-timers (List timer units currently in memory), --all (show all units)
#opção do redirecionador | (piper): Conecta a saída padrão com a entrada padrão de outro comando
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/systemctl.1.html
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/grep.1.html
sudo systemctl list-timers --all | grep -i aide
```
```bash
#habilitando o agendamento diário do AIDE no Ubuntu Server
#opções do comando systemctl: daemon-reload (Reload the systemd manager configuration), enable (Enable one or
#more units), --now (start the unit immediately), status (runtime status information)
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/systemctl.1.html
sudo systemctl daemon-reload
sudo systemctl enable --now dailyaidecheck.timer
sudo systemctl status dailyaidecheck.timer
```
```bash
#executando manualmente a verificação diária do AIDE no Ubuntu Server
#opção do comando systemctl: start (Start (activate) one or more units)
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/systemctl.1.html
sudo systemctl start dailyaidecheck.service
```
```bash
#analisando os Log's e mensagens de erro da verificação diária do AIDE no Ubuntu Server
#opção do comando journalctl: -x (catalog), -e (pager-end), -u (unit)
#mais informações acesse a documentação oficial em: https://www.man7.org/linux/man-pages/man1/journalctl.1.html
sudo journalctl -xeu dailyaidecheck.service
```
```bash
#consultando os relatórios gerados pela verificação diária do AIDE no Ubuntu Server
#opção do comando ls: -l (use a long listing format)
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/ls.1.html
sudo ls -l /var/log/aide/
```

> **OBSERVAÇÃO IMPORTANTE:** Se o seu servidor usa uma versão do pacote que ainda agenda a verificação pelo `cron`, o arquivo fica em `/etc/cron.daily/` com o nome `dailyaidecheck`. Confirme com `ls /etc/cron.daily/ | grep -i aide`. Também é possível integrar o relatório diário com a Observabilidade (Prometheus/Grafana) ou enviar o log para um servidor central de logs.

## 11_ Protegendo a Base de Dados do AIDE no Ubuntu Server

> **OBSERVAÇÃO IMPORTANTE:** A base de dados do AIDE é a **referência de confiança**. Se um invasor conseguir alterar o arquivo `/var/lib/aide/aide.db`, ele pode esconder as próprias alterações. Em ambientes de produção a recomendação é manter uma **cópia da base de dados fora do servidor** (servidor de backup, mídia somente leitura ou armazenamento de objetos em Cloud) e registrar o hash dela em outro local.

```bash
#gerando o hash SHA-512 da base de dados do AIDE no Ubuntu Server
#opção do comando sha512sum: calcula e verifica o hash SHA-512 de arquivos
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/sha512sum.1.html
sudo sha512sum /var/lib/aide/aide.db
```
```bash
#verificando as permissões da base de dados do AIDE no Ubuntu Server (somente o root deve ter acesso)
#opção do comando ls: -l (use a long listing format)
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/ls.1.html
sudo ls -l /var/lib/aide/aide.db
```
```bash
#copiando a base de dados do AIDE para outro servidor no Ubuntu Server
#opção do comando scp: -p (preserves modification times, access times, and file mode bits)
#mais informações acesse a documentação oficial em: https://linux.die.net/man/1/scp
sudo scp -p /var/lib/aide/aide.db SEU_USUÁRIO_REMOTO@ENDEREÇO_IPV4_SERVIDOR_BACKUP:/DIRETÓRIO_DE_BACKUP/
```

## 12_ Entendendo a saída do relatório do AIDE no Ubuntu Server

| **Seção do relatório** | **Descrição** |
| ---------------------- | ------------- |
| **Summary** | Resumo da verificação: total de entradas, quantidade de arquivos adicionados, removidos e alterados. |
| **Added entries** | Arquivos ou diretórios que **não existiam** na base de dados e foram criados depois. |
| **Removed entries** | Arquivos ou diretórios que **existiam** na base de dados e foram apagados. |
| **Changed entries** | Arquivos ou diretórios que existem nos dois estados, mas tiveram algum atributo alterado. |
| **Detailed information about changes** | Lista de cada arquivo alterado com o valor **antigo** e o valor **novo** de cada atributo. |
| **The attributes of the (uncompressed) database(s)** | Lista dos hashes da própria base de dados, para conferência de integridade. |

| **Atributo** | **Descrição** |
| ------------ | ------------- |
| **Permissions** | Permissões do arquivo (`chmod`), ex.: `-rw-r--r--` mudando para `-rw-rw-rw-`. |
| **Uid / Gid** | Usuário e grupo dono do arquivo (`chown`). |
| **Size** | Tamanho do arquivo em bytes. |
| **Mtime** | Data da última modificação do **conteúdo** do arquivo. |
| **Ctime** | Data da última alteração do **inode** (conteúdo, permissões ou dono). |
| **Inode** | Número do inode do arquivo no sistema de arquivos. |
| **Linkcount** | Quantidade de links para o arquivo. |
| **SHA512** | Hash do conteúdo. Se mudou, o conteúdo foi alterado. |
| **ACL / XAttrs** | Listas de controle de acesso e atributos estendidos do arquivo. |

> **OBSERVAÇÃO IMPORTANTE:** Quando o Mtime e o Ctime mudam **sem** mudança no hash, o arquivo foi tocado (`touch`) ou reescrito com o mesmo conteúdo. Quando o hash muda, o conteúdo foi realmente alterado. Os nomes exatos dos campos podem variar levemente entre as versões do AIDE; consulte a saída do seu servidor.

> **OBSERVAÇÃO IMPORTANTE:** COMENTAR NO VÍDEO DE CONFIGURAÇÃO DO AIDE A SEGUINTE FRASE: *Configuração do AIDE On-Premises realizado com sucesso!!! Então #BoraParaPrática que #VavaAprova*
>
> COMPARTILHAR O SELO DO DESAFIO NAS SUAS REDES SOCIAIS DO LINKEDIN: `@Robson Vaamonde` E NO INSTAGRAM: `@procedimentoem` MARCANDO COM AS HASHTAGS ABAIXO E COPIANDO O CONTEÚDO ESTUDADO DESSA INSTALAÇÃO: 
>
> #boraparapratica #boraparaprática #vaamonde #robsonvaamonde #vavaaprova #ubuntu #ubuntuserver #ubuntuserver2604 #aide #aideubuntu #aideubuntuserver #aideubuntuserver2604
>
> LINK DO SELO: https://github.com/vaamonde/ubuntu-2604/blob/main/selos/24-aide.png

---

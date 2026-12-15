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

> **OBSERVAÇÃO IMPORTANTE:** COMENTAR NO VÍDEO DE CONFIGURAÇÃO DO APPARMOR A SEGUINTE FRASE: *Configuração do AppArmor On-Premises realizado com sucesso!!! Então #BoraParaPrática que #VavaAprova*
>
> COMPARTILHAR O SELO DO DESAFIO NAS SUAS REDES SOCIAIS DO LINKEDIN: `@Robson Vaamonde` E NO INSTAGRAM: `@procedimentoem` MARCANDO COM AS HASHTAGS ABAIXO E COPIANDO O CONTEÚDO ESTUDADO DESSA INSTALAÇÃO: 
>
> #boraparapratica #boraparaprática #vaamonde #robsonvaamonde #vavaaprova #ubuntu #ubuntuserver #ubuntuserver2604 #apparmor #apparmorubuntu #apparmorubuntuserver #apparmorubuntuserver2604
>
> LINK DO SELO: https://github.com/vaamonde/ubuntu-2604/blob/main/selos/26-apparmor.png

---

Release Ubuntu Server 26.04: https://documentation.ubuntu.com/release-notes/26.04/<br>
Releases All Ubuntu Server: https://wiki.ubuntu.com/Releases<br>
Ciclo de Lançamento do Ubuntu Server: https://ubuntu.com/about/release-cycle<br>
Ubuntu Advantage for Infrastructure: https://ubuntu.com/advantage<br>
Documentação do AppArmor no Ubuntu Server: https://ubuntu.com/server/docs/how-to/security/apparmor<br>
Documentação de Segurança do Ubuntu (AppArmor): https://documentation.ubuntu.com/security/security-features/privilege-restriction/apparmor/<br>
Wiki do AppArmor: https://gitlab.com/apparmor/apparmor/-/wikis/home<br>
Manual do AppArmor no Ubuntu: https://manpages.ubuntu.com/manpages/resolute/man7/apparmor.7.html<br>

**Conteúdo estudado nessa configuração:**<br>
[#00_ Principais arquivos de configuração desse procedimento no Ubuntu Server](#00_-principais-arquivos-de-configuração-desse-procedimento-no-ubuntu-server)<br>
[#01_ Entendendo o AppArmor no Ubuntu Server](#01_-entendendo-o-apparmor-no-ubuntu-server)<br>
[#02_ Verificando o AppArmor no Ubuntu Server](#02_-verificando-o-apparmor-no-ubuntu-server)<br>
[#03_ Listando os perfis e os processos confinados no Ubuntu Server](#03_-listando-os-perfis-e-os-processos-confinados-no-ubuntu-server)<br>
[#04_ Verificando os perfis dos serviços do curso no Ubuntu Server](#04_-verificando-os-perfis-dos-serviços-do-curso-no-ubuntu-server)<br>
[#05_ Alterando o modo de um perfil no Ubuntu Server](#05_-alterando-o-modo-de-um-perfil-no-ubuntu-server)<br>
[#06_ Consultando as negações do AppArmor nos logs no Ubuntu Server](#06_-consultando-as-negações-do-apparmor-nos-logs-no-ubuntu-server)<br>
[#07_ Criando um perfil com o aa-genprof no Ubuntu Server](#07_-criando-um-perfil-com-o-aa-genprof-no-ubuntu-server)<br>
[#08_ Testando a negação e ajustando o perfil com o aa-logprof no Ubuntu Server](#08_-testando-a-negação-e-ajustando-o-perfil-com-o-aa-logprof-no-ubuntu-server)<br>
[#09_ Recarregando e removendo perfis no Ubuntu Server](#09_-recarregando-e-removendo-perfis-no-ubuntu-server)<br>
[#10_ Verificando a restrição de user namespaces no Ubuntu Server](#10_-verificando-a-restrição-de-user-namespaces-no-ubuntu-server)<br>
[#11_ Verificando o AppArmor e o Snap no Ubuntu Server](#11_-verificando-o-apparmor-e-o-snap-no-ubuntu-server)<br>
[#12_ Mantendo o kernel e o AppArmor atualizados no Ubuntu Server](#12_-mantendo-o-kernel-e-o-apparmor-atualizados-no-ubuntu-server)<br>
[#13_ Auditando o AppArmor com o AuditD e o AIDE no Ubuntu Server](#13_-auditando-o-apparmor-com-o-auditd-e-o-aide-no-ubuntu-server)<br>
--

| **🔐 Tecnologia** | **📖 O que é?** | **🎯 Para que serve?** |
| :---------------- | :-------------- | :--------------------- |
| **AppArmor** | *Application Armor*, módulo de segurança do kernel (LSM) que implementa o controle de acesso obrigatório (MAC). | Limitar o que cada programa pode ler, gravar, executar e acessar na rede, mesmo quando ele roda como `root`. |
| **Perfil (Profile)** | Arquivo de texto que descreve o que um programa específico tem permissão de fazer. | Definir as regras de arquivos, rede e capacidades de um executável. |
| **Modo Enforce** | O perfil **bloqueia** o que não está permitido e registra a tentativa. | Proteger o servidor em produção. |
| **Modo Complain** | O perfil **não bloqueia**, apenas registra o que seria negado. | Criar e testar perfis sem quebrar o serviço. |
| **Unconfined** | Programa sem perfil, limitado somente pelas permissões do Linux (dono, grupo, `chmod`). | É o estado dos programas que ainda não foram confinados. |

> **OBSERVAÇÃO IMPORTANTE:** O AppArmor é o **último nível de proteção** dos serviços que você configurou no curso. Se uma falha no OpenSSH, no Grafana ou em qualquer outro serviço permitir a execução de código, as permissões normais do Linux (DAC) não impedem que um processo `root` leia o `/etc/shadow`. O AppArmor impede, porque a regra está ligada ao **programa** e não ao usuário.

---

[![AppArmor](http://img.youtube.com/vi//0.jpg)]( "AppArmor")

Link da vídeo aula: 

## 00_ Principais arquivos de configuração desse procedimento no Ubuntu Server

| **📁 Diretório/Arquivo** | **📖 Descrição** |
| :----------------------- | :--------------- |
| 📂 **`/etc/apparmor/`** | Diretório de configuração do AppArmor (inclui o `parser.conf`, opções do carregador de perfis). |
| 📂 **`/etc/apparmor.d/`** | Diretório dos **perfis**. O nome do arquivo é o caminho do executável com `/` trocado por `.` (ex.: `/usr/sbin/rsyslogd` = `usr.sbin.rsyslogd`). |
| 📂 **`/etc/apparmor.d/abstractions/`** | Conjuntos de regras prontas e reutilizáveis (`base`, `bash`, `nameservice`, `ssl_certs`). |
| 📂 **`/etc/apparmor.d/tunables/`** | Variáveis usadas nos perfis (`@{HOME}`, `@{PROC}`). |
| 📂 **`/etc/apparmor.d/local/`** | Ajustes locais de cada perfil. **Preservados** nas atualizações do pacote. |
| 📂 **`/etc/apparmor.d/disable/`** | Links simbólicos de perfis **desabilitados**. |
| 🗄️ **`/sys/kernel/security/apparmor/`** | Interface do AppArmor no kernel (perfis carregados e recursos suportados). |
| 📜 **`/var/log/audit/audit.log`** | Eventos de negação (`type=AVC`) quando o AuditD está ativo. |
| 📜 **`/var/log/kern.log`** e **journal** | Eventos de negação (`apparmor="DENIED"`) registrados pelo kernel. |
| 📝 **`/usr/local/bin/teste-apparmor.sh`** | Script de teste criado nesse procedimento para gerar um perfil. |
---

## 01_ Entendendo o AppArmor no Ubuntu Server

| **Controle de acesso** | **Quem decide** | **Exemplo** |
| :--------------------- | :-------------- | :---------- |
| **DAC** (tradicional) | O **dono** do arquivo, com `chmod` e `chown`. O `root` ignora as regras. | Um processo `root` lê o `/etc/shadow`. |
| **MAC** (AppArmor) | O **administrador**, com um perfil ligado ao programa. Vale até para o `root`. | O perfil do programa não lista o `/etc/shadow`, o acesso é negado. |

| **Comparação** | **AppArmor** | **SELinux** |
| :------------- | :----------- | :---------- |
| Base das regras | **Caminho** do arquivo | **Rótulo** (label) em cada arquivo |
| Dificuldade | Mais simples de ler e escrever | Mais detalhado e mais complexo |
| Distribuição padrão | Ubuntu, Debian, SUSE | RHEL, Fedora, CentOS |

> **OBSERVAÇÃO IMPORTANTE:** No Ubuntu o AppArmor já vem instalado e carregado. A partir do Ubuntu 24.04 ele é parte do kernel (não depende de um serviço para ser carregado), e o serviço `apparmor.service` somente **carrega os perfis** da pasta `/etc/apparmor.d/` na inicialização. Sem um perfil carregado para o programa, o AppArmor **não o confina**.

## 02_ Verificando o AppArmor no Ubuntu Server
```bash
#verificando o status do serviço do AppArmor no Ubuntu Server
#opção do comando systemctl: status (runtime status information), --no-pager (do not pipe output into a pager)
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/systemctl.1.html
sudo systemctl status apparmor --no-pager
```
```bash
#verificando se o módulo do AppArmor está habilitado no kernel do Ubuntu Server (resposta esperada: Y)
#opção do comando cat: exibe o conteúdo do arquivo
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/cat.1.html
cat /sys/module/apparmor/parameters/enabled
```
```bash
#verificando o resumo do AppArmor no Ubuntu Server
#mais informações acesse a documentação oficial em: https://manpages.ubuntu.com/manpages/resolute/man8/aa-status.8.html
sudo aa-status
```
```bash
#verificando a versão do carregador de perfis do AppArmor no Ubuntu Server
#opção do comando apparmor_parser: --version (display version information and exit)
#mais informações acesse a documentação oficial em: https://manpages.ubuntu.com/manpages/resolute/man8/apparmor_parser.8.html
sudo apparmor_parser --version
```
```bash
#instalando as ferramentas de administração de perfis do AppArmor no Ubuntu Server
#opção do comando apt: install (install is followed by one or more package names)
#o pacote apparmor-utils contém: aa-genprof, aa-logprof, aa-complain, aa-enforce, aa-disable e aa-unconfined
#mais informações acesse a documentação oficial em: https://manpages.ubuntu.com/manpages/resolute/man8/apt.8.html
sudo apt update
sudo apt install apparmor apparmor-utils
```
```bash
#verificando os pacotes do AppArmor instalados no Ubuntu Server
#opção do comando dpkg: -l (list packages concisely)
#opção do redirecionador | (piper): Conecta a saída padrão com a entrada padrão de outro comando
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/dpkg.1.html
dpkg -l apparmor apparmor-utils | grep ^ii
```

> **OBSERVAÇÃO IMPORTANTE:** O comando `aa-status` deve informar que o módulo do AppArmor está carregado e mostrar a quantidade de perfis em modo **enforce** e em modo **complain**. Se aparecer "apparmor filesystem is not mounted", o AppArmor está **desativado** no kernel (parâmetro `apparmor=0` no GRUB). Nesse caso remova o parâmetro do `GRUB_CMDLINE_LINUX` em `/etc/default/grub`, execute `sudo update-grub` e reinicie o servidor.

## 03_ Listando os perfis e os processos confinados no Ubuntu Server
```bash
#listando os perfis carregados e os processos confinados no Ubuntu Server
#mais informações acesse a documentação oficial em: https://manpages.ubuntu.com/manpages/resolute/man8/aa-status.8.html
sudo aa-status
```
```bash
#listando os processos em execução que estão confinados por um perfil
#opção do comando ps: a (all users), u (user-oriented format), x (processes without a controlling terminal), Z (security context)
#opção do redirecionador | (piper): Conecta a saída padrão com a entrada padrão de outro comando
#opção do comando grep: -v (invert match)
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/ps.1.html
ps auxZ | grep -v '^unconfined'
```
```bash
#listando os serviços com portas de rede abertas que NÃO possuem perfil do AppArmor (unconfined)
#mais informações acesse a documentação oficial em: https://manpages.ubuntu.com/manpages/resolute/man8/aa-unconfined.8.html
sudo aa-unconfined
```
```bash
#listando os arquivos de perfis existentes no Ubuntu Server
#opção do comando ls: -l (use a long listing format)
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/ls.1.html
sudo ls -l /etc/apparmor.d/
```

> **OBSERVAÇÃO IMPORTANTE:** O resultado do `aa-unconfined` é a **lista de serviços de rede desprotegidos** do servidor. É normal que serviços como `sshd`, `chronyd`, `prometheus`, `grafana-server` e `node_exporter` apareçam como `not confined`, pois o Ubuntu não instala perfil para todos os programas. Cada linha dessa lista é um candidato a ganhar um perfil.

## 04_ Verificando os perfis dos serviços do curso no Ubuntu Server

| **🧩 Serviço do curso** | **⚙️ Executável** | **🔎 O que verificar** |
| :---------------------- | :---------------- | :--------------------- |
| **OpenSSH** | `/usr/sbin/sshd` | Existência de perfil e se está confinado |
| **Rsyslog** | `/usr/sbin/rsyslogd` | Perfil `usr.sbin.rsyslogd` |
| **Chrony** | `/usr/sbin/chronyd` | Perfil `usr.sbin.chronyd` |
| **Fail2Ban** | `/usr/bin/fail2ban-server` | Normalmente sem perfil |
| **AuditD** | `/usr/sbin/auditd` | Normalmente sem perfil |
| **Prometheus / Node Exporter** | `/usr/local/bin/...` | Normalmente sem perfil |
| **Grafana** | `/usr/share/grafana/bin/grafana` | Normalmente sem perfil |

```bash
#verificando quais serviços do curso possuem perfil carregado no AppArmor
#opção do redirecionador | (piper): Conecta a saída padrão com a entrada padrão de outro comando
#opções do comando grep: -E (extended regexp), -i (ignore case)
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/grep.1.html
sudo aa-status | grep -Ei 'sshd|rsyslog|chrony|fail2ban|auditd|prometheus|grafana|node_exporter'
```
```bash
#verificando quais arquivos de perfil existem para os serviços do curso
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/ls.1.html
sudo ls /etc/apparmor.d/ | grep -Ei 'sshd|rsyslog|chrony|fail2ban|audit|prometheus|grafana|node_exporter'
```

> **OBSERVAÇÃO IMPORTANTE:** **Não crie perfil para o `sshd` nesse procedimento.** Um perfil mal escrito para o OpenSSH pode bloquear o seu acesso remoto ao servidor e exige acesso ao console para ser corrigido. O OpenSSH já foi protegido nos procedimentos anteriores (chaves, 2FA-TOTP, Fail2Ban, UFW e TCP Wrappers). Para aprender a criar perfis, vamos usar um **script de teste** nas seções 07 e 08.

## 05_ Alterando o modo de um perfil no Ubuntu Server

> **OBSERVAÇÃO IMPORTANTE:** Os comandos dessa seção usam o perfil do `rsyslogd` como exemplo. Confira na seção 04 se o arquivo `/etc/apparmor.d/usr.sbin.rsyslogd` existe no seu servidor. Se não existir, escolha outro perfil que apareça no `aa-status`.

```bash
#colocando o perfil do Rsyslog em modo complain (registra, mas não bloqueia)
#mais informações acesse a documentação oficial em: https://manpages.ubuntu.com/manpages/resolute/man8/aa-complain.8.html
sudo aa-complain /etc/apparmor.d/usr.sbin.rsyslogd
```
```bash
#verificando o modo do perfil do Rsyslog
#opção do redirecionador | (piper): Conecta a saída padrão com a entrada padrão de outro comando
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/grep.1.html
sudo aa-status | grep -i -B1 -A1 rsyslogd
```
```bash
#voltando o perfil do Rsyslog para o modo enforce (bloqueia e registra)
#mais informações acesse a documentação oficial em: https://manpages.ubuntu.com/manpages/resolute/man8/aa-enforce.8.html
sudo aa-enforce /etc/apparmor.d/usr.sbin.rsyslogd
```
```bash
#verificando novamente o modo do perfil do Rsyslog
sudo aa-status | grep -i -B1 -A1 rsyslogd
```

| **Comando** | **Efeito** |
| :---------- | :--------- |
| `aa-enforce` | O perfil bloqueia o que não está permitido e registra. |
| `aa-complain` | O perfil só registra (usar para criar ou depurar perfis). |
| `aa-audit` | Registra também os acessos **permitidos** (volume alto de logs). |
| `aa-disable` | Desabilita o perfil (cria o link em `/etc/apparmor.d/disable/` e descarrega o perfil). |

> **OBSERVAÇÃO IMPORTANTE:** Se um serviço parar de funcionar depois de uma atualização, **não desabilite o AppArmor inteiro**. Coloque somente o perfil daquele serviço em modo `complain`, consulte os logs da seção 06 e ajuste o perfil. O modo `complain` mantém o serviço funcionando e mostra exatamente o que o perfil precisa permitir.

## 06_ Consultando as negações do AppArmor nos logs no Ubuntu Server
```bash
#consultando as negações do AppArmor registradas pelo kernel no Ubuntu Server
#opção do comando journalctl: -k (show kernel messages from current boot), --no-pager (do not pipe output into a pager)
#opção do redirecionador | (piper): Conecta a saída padrão com a entrada padrão de outro comando
#opção do comando grep: -i (ignore case)
#mais informações acesse a documentação oficial em: https://www.man7.org/linux/man-pages/man1/journalctl.1.html
sudo journalctl -k --no-pager | grep -i 'apparmor='
```
```bash
#consultando as negações do AppArmor no arquivo de log do kernel (gerado pelo Rsyslog)
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/grep.1.html
sudo grep -i 'apparmor=' /var/log/kern.log
```
```bash
#consultando as negações do AppArmor registradas pelo AuditD (eventos do tipo AVC)
#opção do comando ausearch: -i (Interpret numeric entities into text), -m (Search for an event matching the given message type)
#opção do comando aureport: -a (avc report), --summary (summary report), -i (interpret)
#mais informações acesse a documentação oficial em: https://linux.die.net/man/8/ausearch
#mais informações acesse a documentação oficial em: https://linux.die.net/man/8/aureport
sudo ausearch -i -m AVC
sudo aureport -a --summary -i
```

> **OBSERVAÇÃO IMPORTANTE:** Dependendo de o AuditD estar ativo, o evento de negação aparece no `audit.log` (tipo `AVC`), no journal e no `kern.log`, ou em mais de um deles. Consulte as três fontes. O **Ubuntu Log Auditor** (último procedimento do curso) já classifica os eventos `AVC` e `APPARMOR_DENIED` do `audit.log` como eventos críticos.

> **OBSERVAÇÃO IMPORTANTE:** Regras de negação **explícitas** (`deny` dentro do perfil) **não geram log**. Para negar **e** registrar, use `audit deny` na regra do perfil.

| **Campo do log** | **Significado** |
| :--------------- | :-------------- |
| `apparmor="DENIED"` | O acesso foi negado (`ALLOWED` = permitido no modo complain). |
| `operation="open"` | Operação tentada (`open`, `exec`, `mknod`, `connect`, `file_perm`). |
| `class="file"` | Tipo de recurso (arquivo, rede, capacidade). |
| `profile="..."` | Perfil que negou o acesso. |
| `name="/etc/shadow"` | Caminho do arquivo acessado. |
| `comm="cat"` e `pid=` | Nome e número do processo que tentou o acesso. |
| `requested_mask="r"` | Permissão pedida (`r` leitura, `w` escrita, `x` execução). |
| `denied_mask="r"` | Permissão que foi negada. |
| `fsuid=0 ouid=0` | Usuário do processo e dono do arquivo (0 = `root`). |

## 07_ Criando um perfil com o aa-genprof no Ubuntu Server

> **OBSERVAÇÃO IMPORTANTE:** Para aprender sem risco, vamos criar um **script de teste** que lê um arquivo e grava outro, e gerar o perfil dele com o `aa-genprof`. O `aa-genprof` coloca o programa em modo `complain`, observa o que ele faz e pergunta o que deve ser permitido. Antes de gerar um perfil de um serviço real, planeje os testes: iniciar, parar, recarregar e usar todas as funções do programa.

```bash
#criando o script de teste do AppArmor no Ubuntu Server
#mais informações acesse a documentação oficial em: https://linux.die.net/man/1/vi
sudo vim /usr/local/bin/teste-apparmor.sh
```
```bash
#habilitando o número de linhas do arquivo teste-apparmor.sh
ESC SHIFT :set number <Enter>
```
```bash
#entrando no modo de edição do editor de texto VIM
INSERT
```
```bash
#conteúdo do script de teste do AppArmor
#!/bin/bash
# Script de teste do AppArmor - Bora para Prática
echo "Hostname do servidor: $(cat /etc/hostname)"
date > /tmp/teste-apparmor.txt
echo "Arquivo gravado em /tmp/teste-apparmor.txt"
```
```bash
#salvar e sair do arquivo
ESC SHIFT :x <Enter>
```
```bash
#alterando o dono e as permissões do script de teste (somente o root altera, todos executam)
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/chown.1.html
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/chmod.1.html
sudo chown root:root /usr/local/bin/teste-apparmor.sh
sudo chmod 0755 /usr/local/bin/teste-apparmor.sh
```
```bash
#executando o script de teste sem perfil (deve funcionar normalmente)
/usr/local/bin/teste-apparmor.sh
```
```bash
#iniciando o gerador de perfil do AppArmor para o script de teste (Terminal 1)
#mais informações acesse a documentação oficial em: https://manpages.ubuntu.com/manpages/resolute/man8/aa-genprof.8.html
sudo aa-genprof /usr/local/bin/teste-apparmor.sh
```
```bash
#executando o script de teste enquanto o aa-genprof observa (Terminal 2)
/usr/local/bin/teste-apparmor.sh
```
```bash
#voltando para o Terminal 1 do aa-genprof e seguindo o fluxo abaixo
# S => (S)can system log for AppArmor events: o aa-genprof lê os logs e mostra cada acesso encontrado
# A => (A)llow: permite o acesso (use para: /etc/hostname leitura, /tmp/teste-apparmor.txt escrita, comandos cat e date)
# I => (I)nherit: o comando executado herda o perfil do script (recomendado para cat e date)
# D => (D)eny: nega o acesso
# S => (S)ave Changes: salva o perfil depois de responder todas as perguntas
# F => (F)inish: finaliza o gerador de perfil
```
```bash
#verificando o perfil gerado pelo aa-genprof no Ubuntu Server
#opção do comando cat: -n (number line)
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/cat.1.html
sudo cat -n /etc/apparmor.d/usr.local.bin.teste-apparmor.sh
```
```bash
#verificando se o perfil do script de teste está carregado em modo enforce
#opção do redirecionador | (piper): Conecta a saída padrão com a entrada padrão de outro comando
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/grep.1.html
sudo aa-status | grep -i teste-apparmor
```

Exemplo do perfil gerado (o seu pode variar, de acordo com as respostas do `aa-genprof`):

```bash
#include <tunables/global>

/usr/local/bin/teste-apparmor.sh {
  #include <abstractions/base>
  #include <abstractions/bash>

  /etc/hostname r,
  /tmp/teste-apparmor.txt rw,
  /usr/bin/bash ix,
  /usr/bin/cat ix,
  /usr/bin/date ix,
  /usr/local/bin/teste-apparmor.sh r,
}
```

> **OBSERVAÇÃO IMPORTANTE:** Leia o perfil: cada linha termina com **vírgula**, e o final da linha define a permissão (`r` leitura, `w` escrita, `ix` executa e o programa filho **herda** o mesmo perfil). O que **não está** no perfil é **negado**, mesmo para o usuário `root`.

## 08_ Testando a negação e ajustando o perfil com o aa-logprof no Ubuntu Server
```bash
#adicionando ao script de teste um acesso que o perfil NÃO permite (leitura do /etc/shadow)
#opção do comando tee: -a (append to the given FILEs, do not overwrite)
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/tee.1.html
echo 'cat /etc/shadow' | sudo tee -a /usr/local/bin/teste-apparmor.sh
```
```bash
#executando o script de teste como root com o perfil em modo enforce
#o acesso ao /etc/shadow deve ser NEGADO (Permission denied) mesmo para o usuário root
sudo /usr/local/bin/teste-apparmor.sh
```
```bash
#consultando a negação registrada nos logs do Ubuntu Server
#opção do comando journalctl: -k (kernel messages), --no-pager (do not pipe output into a pager)
#opção do comando grep: -i (ignore case)
#mais informações acesse a documentação oficial em: https://www.man7.org/linux/man-pages/man1/journalctl.1.html
sudo journalctl -k --no-pager | grep -i 'teste-apparmor'
sudo ausearch -i -m AVC | grep -i 'teste-apparmor'
```
```bash
#analisando os logs e atualizando o perfil de acordo com os eventos registrados
#mais informações acesse a documentação oficial em: https://manpages.ubuntu.com/manpages/resolute/man8/aa-logprof.8.html
sudo aa-logprof
```
```bash
#no aa-logprof, para o acesso ao /etc/shadow responder (D)eny (negar), pois o script não deve ler esse arquivo
#depois salvar com (S)ave Changes
```
```bash
#removendo do script de teste a linha que lê o /etc/shadow
#opção do comando sed: -i (edit files in place), /padrão/d (delete lines that match)
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/sed.1.html
sudo sed -i '\#cat /etc/shadow#d' /usr/local/bin/teste-apparmor.sh
```
```bash
#executando novamente o script de teste (deve funcionar sem negações)
/usr/local/bin/teste-apparmor.sh
```

> **OBSERVAÇÃO IMPORTANTE:** Esse é o ponto principal do AppArmor: o script rodou como **`root`**, o `/etc/shadow` permite leitura ao `root` nas permissões do Linux, mas o **perfil negou o acesso**. Se o serviço de um servidor for invadido, o invasor fica limitado ao que o perfil permite.

## 09_ Recarregando e removendo perfis no Ubuntu Server
```bash
#fazendo o backup de um perfil antes de editá-lo no Ubuntu Server
#opção do comando cp: -v (verbose)
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/cp.1.html
sudo cp -v /etc/apparmor.d/usr.local.bin.teste-apparmor.sh /etc/apparmor.d/usr.local.bin.teste-apparmor.sh.old
```
```bash
#recarregando um perfil depois de editá-lo
#opção do comando apparmor_parser: -r (replace: substitui o perfil já carregado no kernel)
#mais informações acesse a documentação oficial em: https://manpages.ubuntu.com/manpages/resolute/man8/apparmor_parser.8.html
sudo apparmor_parser -r /etc/apparmor.d/usr.local.bin.teste-apparmor.sh
```
```bash
#recarregando todos os perfis do AppArmor no Ubuntu Server
#opção do comando systemctl: reload (Asks all units to reload their configuration)
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/systemctl.1.html
sudo systemctl reload apparmor.service
```
```bash
#removendo o perfil do script de teste do kernel (descarregando o perfil)
#opção do comando apparmor_parser: -R (remove: remove o perfil do kernel)
#mais informações acesse a documentação oficial em: https://manpages.ubuntu.com/manpages/resolute/man8/apparmor_parser.8.html
sudo apparmor_parser -R /etc/apparmor.d/usr.local.bin.teste-apparmor.sh
```
```bash
#removendo os arquivos do teste do Ubuntu Server (perfil, backup, script e arquivo temporário)
#opção do comando rm: -v (verbose)
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/rm.1.html
sudo rm -v /etc/apparmor.d/usr.local.bin.teste-apparmor.sh /etc/apparmor.d/usr.local.bin.teste-apparmor.sh.old
sudo rm -v /usr/local/bin/teste-apparmor.sh /tmp/teste-apparmor.txt
```
```bash
#confirmando que o perfil do script de teste não está mais carregado
sudo aa-status | grep -i teste-apparmor
```

> **OBSERVAÇÃO IMPORTANTE:** Para **desabilitar** um perfil de forma permanente, crie um link do perfil no diretório `disable/` e descarregue o perfil: `sudo ln -s /etc/apparmor.d/NOME_DO_PERFIL /etc/apparmor.d/disable/` e `sudo apparmor_parser -R /etc/apparmor.d/NOME_DO_PERFIL`. Para **habilitar** novamente: `sudo rm /etc/apparmor.d/disable/NOME_DO_PERFIL` e `cat /etc/apparmor.d/NOME_DO_PERFIL | sudo apparmor_parser -a`.

> **OBSERVAÇÃO IMPORTANTE:** Para personalizar um perfil que **veio com um pacote** (como o `rsyslogd`), **não edite o arquivo original**: acrescente as regras no arquivo de mesmo nome dentro de `/etc/apparmor.d/local/` (por exemplo `/etc/apparmor.d/local/usr.sbin.rsyslogd`) e recarregue o perfil. Assim a personalização é preservada nas atualizações do pacote.

## 10_ Verificando a restrição de user namespaces no Ubuntu Server
```bash
#verificando se a restrição de user namespaces sem privilégio está ativa (valor 1 = ativa)
#opção do comando sysctl: (sem opção) exibe o valor do parâmetro do kernel
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man8/sysctl.8.html
sysctl kernel.apparmor_restrict_unprivileged_userns
```
```bash
#verificando onde o valor é definido no Ubuntu Server
#opções do comando grep: -r (recursive), -n (line number), -i (ignore case)
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/grep.1.html
sudo grep -rni 'apparmor' /usr/lib/sysctl.d/ /etc/sysctl.d/ 2>/dev/null
```
```bash
#testando a criação de um user namespace por um usuário comum sem perfil (deve ser negada quando a restrição está ativa)
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/unshare.1.html
unshare --user --map-root-user id
```

> **OBSERVAÇÃO IMPORTANTE:** *User namespaces* permitem que um usuário comum seja "root" dentro de um ambiente isolado, e são usados em cadeias de exploração de falhas do kernel. No Ubuntu, o AppArmor **só permite** a criação de user namespaces sem privilégio para programas que possuem um perfil com a regra `userns`. **Não desabilite** esse parâmetro (`kernel.apparmor_restrict_unprivileged_userns=0`): ele reduz a superfície de ataque do kernel. Aplicações que precisam do recurso (navegadores, containers sem privilégio) recebem um perfil com `userns`.

## 11_ Verificando o AppArmor e o Snap no Ubuntu Server
```bash
#verificando se o Snap está instalado e quais pacotes snap existem no Ubuntu Server
#mais informações acesse a documentação oficial em: https://manpages.ubuntu.com/manpages/resolute/man8/snap.8.html
snap list
```
```bash
#verificando os perfis do AppArmor criados automaticamente pelo Snap
#opção do redirecionador | (piper): Conecta a saída padrão com a entrada padrão de outro comando
#opção do comando grep: -i (ignore case), -c (count)
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/grep.1.html
sudo aa-status | grep -ic 'snap\.'
```

> **OBSERVAÇÃO IMPORTANTE:** Cada pacote **Snap** instalado recebe automaticamente um perfil do AppArmor (`snap.NOME.APLICAÇÃO`), por isso o Snap é a forma de distribuição com **o confinamento mais completo** do Ubuntu. Se o comando `snap` não existir no seu servidor, ignore essa seção. O hardening do Snap é assunto do próximo curso.

## 12_ Mantendo o kernel e o AppArmor atualizados no Ubuntu Server

> **OBSERVAÇÃO IMPORTANTE:** O AppArmor vive **dentro do kernel**, por isso falhas nele são sérias. Em 2026 a empresa Qualys divulgou o conjunto de vulnerabilidades **CrackArmor** (CVE-2026-23268 a CVE-2026-23411), que permitem a um usuário local sem privilégio carregar, substituir e remover perfis do AppArmor e, em alguns casos, obter acesso `root`. A correção exige **atualizar o kernel e reiniciar** o servidor, além de atualizar os pacotes `sudo` e `util-linux`. Confirme o status do seu servidor no Ubuntu CVE Tracker: https://ubuntu.com/security/vulnerabilities/crackarmor

```bash
#verificando a versão do kernel em execução no Ubuntu Server
#opção do comando uname: -r (kernel release)
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/uname.1.html
uname -r
```
```bash
#verificando a versão dos pacotes sudo e util-linux no Ubuntu Server
#opção do comando dpkg: -l (list packages concisely)
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/dpkg.1.html
dpkg -l 'sudo*' 'util-linux' | grep ^ii
```
```bash
#atualizando os pacotes do Ubuntu Server
#opção do comando apt: update (Resynchronize the package index files), upgrade (install available upgrades)
#mais informações acesse a documentação oficial em: https://manpages.ubuntu.com/manpages/resolute/man8/apt.8.html
sudo apt update
sudo apt upgrade
```
```bash
#verificando se o servidor precisa ser reiniciado depois da atualização
#opção do comando cat: exibe o conteúdo do arquivo
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man1/cat.1.html
cat /var/run/reboot-required 2>/dev/null || echo "Não é necessário reiniciar o servidor"
```
```bash
#verificando o status de segurança dos pacotes pelo Ubuntu Pro (configurado no procedimento 03)
#mais informações acesse a documentação oficial em: https://documentation.ubuntu.com/pro-client/en/latest/
sudo pro security-status
```

## 13_ Auditando o AppArmor com o AuditD e o AIDE no Ubuntu Server

> **OBSERVAÇÃO IMPORTANTE:** Quem consegue alterar um perfil do AppArmor consegue **desligar a proteção** de um serviço. Por isso o diretório `/etc/apparmor.d/` já era auditado pelo AuditD (chave `apparmor_changes`) e monitorado pelo AIDE. Nesse procedimento acrescentamos também o diretório de configuração `/etc/apparmor/` (chave `apparmor_conf_changes`).

```bash
#atualizando o arquivo de regras do AuditD do Github
#opção do comando wget: -v (verbose), -O (output file)
#mais informações acesse a documentação oficial em: https://linux.die.net/man/1/wget
sudo wget -v -O /etc/audit/rules.d/50-srvvaamonde.rules https://raw.githubusercontent.com/vaamonde/ubuntu-2604/main/conf/50-srvvaamonde.rules
```
```bash
#carregando as regras do AuditD no Ubuntu Server
#opção do comando augenrules: --load (load old or newly built rules into the kernel)
#mais informações acesse a documentação oficial em: https://man7.org/linux/man-pages/man8/augenrules.8.html
sudo augenrules --load
```
```bash
#verificando as regras de auditoria do AppArmor carregadas no Ubuntu Server
#opção do comando auditctl: -l (List all rules 1 per line)
#mais informações acesse a documentação oficial em: https://linux.die.net/man/8/auditctl
sudo auditctl -l | grep apparmor
```
```bash
#atualizando o arquivo de configuração do AIDE do Github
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
#verificando as alterações encontradas pelo AIDE (esperado: o diretório /etc/apparmor.d com o perfil criado e removido no teste)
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
#consultando quem alterou os perfis do AppArmor durante o procedimento (criação e remoção do perfil de teste)
#opção do comando ausearch: -i (Interpret numeric entities into text), -k (Search for an event based on the given key string)
#mais informações acesse a documentação oficial em: https://linux.die.net/man/8/ausearch
sudo ausearch -i -k apparmor_changes
```

> **OBSERVAÇÃO IMPORTANTE:** Com o AppArmor concluímos o **hardening do Ubuntu Server 26.04**: os eventos dos serviços são registrados (Syslog), as alterações em arquivos são detectadas (AIDE), as ações dos usuários são auditadas (AuditD) e os serviços ficam confinados (AppArmor). O próximo e último procedimento do curso é o **Ubuntu Log Auditor**, que consolida em um painel web os logs de todos esses serviços.

> **OBSERVAÇÃO IMPORTANTE:** COMENTAR NO VÍDEO DE CONFIGURAÇÃO DO APPARMOR A SEGUINTE FRASE: *Configuração do AppArmor On-Premises realizado com sucesso!!! Então #BoraParaPrática que #VavaAprova*
>
> COMPARTILHAR O SELO DO DESAFIO NAS SUAS REDES SOCIAIS DO LINKEDIN: `@Robson Vaamonde` E NO INSTAGRAM: `@procedimentoem` MARCANDO COM AS HASHTAGS ABAIXO E COPIANDO O CONTEÚDO ESTUDADO DESSA INSTALAÇÃO: 
>
> #boraparapratica #boraparaprática #vaamonde #robsonvaamonde #vavaaprova #ubuntu #ubuntuserver #ubuntuserver2604 #apparmor #apparmorubuntu #apparmorubuntuserver #apparmorubuntuserver2604
>
> LINK DO SELO: https://github.com/vaamonde/ubuntu-2604/blob/main/selos/26-apparmor.png

---

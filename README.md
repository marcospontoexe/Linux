# Linux

Anotações de estudo sobre o uso do Linux pela linha de comando, escritas com base no Ubuntu. Começam pelo básico (comandos, diretórios, pacotes, permissões e scripts) e seguem para tarefas comuns em robótica e sistemas embarcados: dar um nome fixo à porta USB de um Arduino ou ESP32, iniciar um programa junto com o sistema, acessar outra máquina por SSH e configurar a rede pelo terminal.

O texto é para quem já tem o Linux instalado e quer aprender a usar o terminal. Quase tudo vale para qualquer distribuição baseada em Debian, e os pontos que mudam conforme a versão do Ubuntu estão indicados.

## Índice

- [Terminal e linha de comando](#terminal-e-linha-de-comando)
  - [Emuladores de terminal](#emuladores-de-terminal)
  - [Estrutura de um comando](#estrutura-de-um-comando)
  - [Atalhos e o sudo](#atalhos-e-o-sudo)
- [Comandos básicos](#comandos-básicos)
  - [Navegar entre diretórios](#navegar-entre-diretórios)
  - [Trabalhar com arquivos e diretórios](#trabalhar-com-arquivos-e-diretórios)
  - [Ajuda e histórico](#ajuda-e-histórico)
- [Estrutura de diretórios](#estrutura-de-diretórios)
- [Curingas](#curingas)
- [Instalar e remover programas](#instalar-e-remover-programas)
  - [apt](#apt)
  - [aptitude](#aptitude)
  - [dpkg](#dpkg)
- [Permissões](#permissões)
  - [Como ler as permissões](#como-ler-as-permissões)
  - [Alterar permissões com chmod](#alterar-permissões-com-chmod)
  - [Notação numérica](#notação-numérica)
  - [Permissões especiais](#permissões-especiais)
  - [Listas de controle de acesso](#listas-de-controle-de-acesso)
- [Desligar com sudo sem senha](#desligar-com-sudo-sem-senha)
- [Nome fixo para dispositivos USB](#nome-fixo-para-dispositivos-usb)
  - [Como o udev cria o nome fixo](#como-o-udev-cria-o-nome-fixo)
  - [Qual atributo usar](#qual-atributo-usar)
  - [Pelo fabricante e modelo](#pelo-fabricante-e-modelo)
  - [Pelo número de série](#pelo-número-de-série)
  - [Pela porta USB física](#pela-porta-usb-física)
  - [As opções MODE e GROUP](#as-opções-mode-e-group)
- [Scripts Bash](#scripts-bash)
  - [Criar e executar um script](#criar-e-executar-um-script)
  - [Passar parâmetros para o script](#passar-parâmetros-para-o-script)
- [Serviços com systemd](#serviços-com-systemd)
  - [Criar um serviço passo a passo](#criar-um-serviço-passo-a-passo)
  - [Tipos de serviço](#tipos-de-serviço)
  - [Exemplo completo comentado](#exemplo-completo-comentado)
  - [Logs coloridos com colout](#logs-coloridos-com-colout)
- [Criar um alias](#criar-um-alias)
- [Encerrar processos](#encerrar-processos)
- [SSH](#ssh)
- [Rede com nmcli](#rede-com-nmcli)
  - [Cadastrar uma rede Wi-Fi](#cadastrar-uma-rede-wi-fi)
  - [Trocar de rede quando o acesso é pelo hotspot](#trocar-de-rede-quando-o-acesso-é-pelo-hotspot)
  - [Definir um IP fixo](#definir-um-ip-fixo)
  - [Prioridade entre redes](#prioridade-entre-redes)
- [Material de apoio](#material-de-apoio)

## Terminal e linha de comando

O terminal é a janela onde você digita comandos de texto. Quem interpreta e executa esses comandos é o shell, que no Ubuntu é o Bash. Por isso, trocar de terminal não muda nada nos comandos: todos os terminais abaixo conversam com o mesmo shell.

### Emuladores de terminal

Cada ambiente gráfico traz um terminal próprio, e outros podem ser instalados pelo [apt](#apt):

| Terminal | Origem | O que oferece |
| --- | --- | --- |
| GNOME Terminal | terminal tradicional do GNOME, o ambiente gráfico do Ubuntu | abas e perfis de cores |
| Konsole | terminal padrão do KDE | divisão da janela e muitas opções de configuração |
| Xfce Terminal | terminal padrão do Xfce | leve, bom para computadores mais modestos |
| Terminator | instalado à parte (`sudo apt install terminator`) | divide a janela em vários terminais, útil para acompanhar vários programas ao mesmo tempo |
| Tilix | instalado à parte (`sudo apt install tilix`) | divisão em mosaico e abas |

### Estrutura de um comando

Uma linha de comando tem três partes, nesta ordem: o nome do comando, as opções e os argumentos.

```bash
ls -l /home
```

- `ls` é o comando. Ele lista arquivos e diretórios.
- `-l` é uma opção (também chamada de flag). As opções mudam o comportamento padrão do comando; aqui, pedem a listagem em formato longo, com permissões, dono e tamanho.
- `/home` é o argumento, o arquivo ou diretório sobre o qual o comando age.

Algumas regras valem para quase todos os comandos:

- Opções curtas têm um hífen e uma letra (`ls -a`), e opções longas têm dois hífens e uma palavra (`ls --all`). Essas duas fazem a mesma coisa: incluem os arquivos ocultos na lista.
- Várias opções curtas podem ser juntadas. `ls -l -a -h` e `ls -lah` são o mesmo comando: formato longo, com os ocultos e com tamanhos legíveis (K, M, G).
- Opções e argumentos podem faltar. `ls` sozinho lista o diretório atual, e `cd /home` não usa nenhuma opção.
- O Linux diferencia maiúsculas de minúsculas em tudo. `ls -a` e `ls -A` são opções diferentes, e `Documentos` e `documentos` seriam duas pastas distintas. Quase todos os comandos têm nome em minúsculas.
- Nomes com espaço precisam de aspas ou de uma barra invertida antes de cada espaço: `cd "Área de Trabalho"` ou `cd Área\ de\ Trabalho`. Sem isso, o shell entende cada palavra como um argumento separado.
- Para ver as opções de um comando, use `--help` (por exemplo, `ls --help`) ou o manual, com `man ls`. Não conte com o `-h` para isso: em muitos comandos ele quer dizer outra coisa (no `ls`, "tamanhos legíveis").

### Atalhos e o sudo

- **Tab** completa o nome do comando, arquivo ou diretório que você começou a digitar. Apertado duas vezes, mostra as possibilidades quando há mais de uma.
- As setas **↑** e **↓** percorrem os comandos digitados antes.
- **Ctrl+C** interrompe o comando que está rodando. É assim que se sai de comandos que não terminam sozinhos, como `ping` ou `journalctl -f`.
- Como o Ctrl+C já tem essa função, copiar e colar no terminal usam **Ctrl+Shift+C** e **Ctrl+Shift+V**.

Escrever `sudo` antes de um comando faz ele rodar como administrador, o usuário root. O sistema pede a sua senha e só aceita se o seu usuário tiver essa permissão (no Ubuntu, quem está no grupo `sudo`). O `sudo` é necessário para instalar programas, editar configurações em `/etc` e mexer em arquivos de outros usuários:

```bash
sudo apt update
```

Vários passos deste README editam arquivos com o nano, um editor de texto que roda no próprio terminal. Para salvar e sair dele, aperte **Ctrl+X**, depois **Y** (ou **S**, se o sistema estiver em português) e **Enter**.

## Comandos básicos

### Navegar entre diretórios

Os diretórios (pastas) formam uma árvore que começa na raiz, `/`. Um caminho absoluto começa na raiz, como `/home/ubuntu/projetos`. Um caminho relativo parte do diretório em que você está: dentro de `/home/ubuntu`, o caminho `projetos` aponta para o mesmo lugar. Dois nomes especiais aparecem o tempo todo: `.` é o diretório atual e `..` é o diretório pai, um nível acima.

Os exemplos deste README usam `ubuntu` como nome de usuário. Troque pelo seu, que o comando `whoami` mostra.

| Comando | O que faz |
| --- | --- |
| `pwd` | mostra o caminho absoluto do diretório atual |
| `ls` | lista os arquivos e diretórios do diretório atual |
| `ls -l` | lista em formato longo: permissões, dono, tamanho e data (explicado em [Permissões](#permissões)) |
| `ls -a` | inclui os arquivos ocultos, cujo nome começa com ponto, como `.bashrc`; para esconder um arquivo, basta renomeá-lo com um ponto na frente |
| `cd /home/ubuntu` | entra no diretório indicado |
| `cd ..` | sobe um nível |
| `cd ~` (ou só `cd`) | volta para a sua pasta pessoal, `/home/seu_usuario` |
| `cd /` | vai para a raiz |

### Trabalhar com arquivos e diretórios

| Comando | O que faz |
| --- | --- |
| `cat notas.txt` | mostra o conteúdo do arquivo na tela |
| `touch notas.txt` | cria um arquivo vazio; se ele já existe, só atualiza a data de modificação |
| `mkdir projetos` | cria um diretório |
| `mkdir pasta1 pasta2 pasta3` | cria vários diretórios de uma vez |
| `mkdir -p projetos/robo/logs` | cria o caminho inteiro, inclusive os diretórios intermediários que ainda não existem |
| `mkdir -p "projetos/robo/sub diretório"` | o mesmo, com espaço no nome |
| `cp notas.txt backup/` | copia o arquivo para o diretório `backup` |
| `cp -r projetos/ backup/` | copia um diretório com todo o conteúdo |
| `mv notas.txt backup/` | move o arquivo para o diretório `backup` |
| `mv notas.txt relatorio.txt` | renomeia o arquivo (move para o mesmo lugar, com outro nome) |
| `rm notas.txt` | apaga o arquivo |
| `rm -r projetos/` | apaga um diretório e tudo o que há dentro |

O `rm` não usa lixeira, e o que ele apaga não volta. Confira o caminho antes de rodar, principalmente com `rm -r`.

Sem o `-p`, o `mkdir` falha quando algum diretório do meio do caminho não existe, com a mensagem `No such file or directory`.

A opção `-m` cria o diretório já com as permissões indicadas, na [notação numérica](#notação-numérica):

```bash
mkdir -m 755 publico
mkdir -m 755 -p "this/is/my/linux/exam"
```

Junto com o `-p`, o `-m` vale só para o último diretório (`exam`). Os intermediários (`this`, `is`, `my` e `linux`) recebem as permissões padrão, em geral `755`.

### Ajuda e histórico

| Comando | O que faz |
| --- | --- |
| `man ls` | abre o manual do comando; as setas rolam o texto e `q` sai |
| `ls --help` | mostra um resumo das opções |
| `history` | lista os comandos digitados, cada um com um número |
| `!42` | executa de novo o comando de número 42 do `history` |

## Estrutura de diretórios

O Linux tem uma árvore única de diretórios, que começa na raiz `/`. Não existem unidades como `C:` e `D:`: pendrives e outros discos aparecem como diretórios dentro dessa árvore, em geral em `/media` ou `/mnt`.

| Diretório | O que guarda |
| --- | --- |
| `/bin` | comandos básicos usados no terminal, como `ls` e `cp` |
| `/sbin` | comandos de administração do sistema, normalmente usados pelo root ou com `sudo` |
| `/boot` | o kernel e os arquivos necessários para ligar o sistema |
| `/dev` | arquivos que representam dispositivos: discos (`/dev/sda`), portas seriais (`/dev/ttyUSB0`) etc. |
| `/etc` | arquivos de configuração do sistema e dos programas |
| `/home` | as pastas pessoais dos usuários, como `/home/ubuntu` |
| `/root` | a pasta pessoal do usuário root |
| `/lib` | bibliotecas compartilhadas pelos programas e módulos do kernel |
| `/media` | onde o sistema monta sozinho pendrives, cartões de memória e CDs |
| `/mnt` | ponto para montar discos à mão, de forma temporária |
| `/opt` | programas de terceiros que não vêm dos repositórios da distribuição |
| `/proc` | diretório virtual com informações do kernel e dos processos em execução; não ocupa espaço em disco |
| `/run` | dados que os programas criam enquanto rodam, como sockets e arquivos com o número de cada processo; é esvaziado a cada reinicialização |
| `/tmp` | arquivos temporários, que podem ser apagados na reinicialização |
| `/usr` | a maior parte dos programas, bibliotecas e documentação instalados |
| `/var` | dados que mudam com o uso: logs (`/var/log`), cache, filas de impressão |

Nas versões recentes do Ubuntu, `/bin`, `/sbin` e `/lib` são links para `/usr/bin`, `/usr/sbin` e `/usr/lib`. Na prática, os comandos moram em `/usr`.

## Curingas

Curingas (em inglês, *globs*) são caracteres que o shell troca por nomes de arquivos antes de executar o comando. Em `ls *.conf`, por exemplo, o shell procura no diretório atual todos os nomes terminados em `.conf` e entrega essa lista ao `ls`. Eles lembram as expressões regulares (regex), mas são outra coisa e têm regras mais simples.

| Curinga | Combina com | Exemplo |
| --- | --- | --- |
| `*` | qualquer sequência de caracteres, inclusive nenhuma | `ls cat*` lista `cat`, `cat2` e `catalogo.txt` |
| `?` | exatamente um caractere | `ls ?sys` lista `1sys` e `asys`, mas não `sys` nem `xxsys` |
| `[a-o]` | um caractere dentro do intervalo | `ls c[a-o]*` lista os nomes que começam com `c` seguido de uma letra de `a` a `o` |
| `[ao]` | um dos caracteres listados | `ls c[ao]*` lista os nomes que começam com `ca` ou `co` |
| `[ah-o]` | lista e intervalo juntos | `ls c[ah-o]*` aceita, depois do `c`, um `a` ou uma letra de `h` a `o` |
| `{conf,old}` | cada uma das alternativas (expansão de chaves) | `ls *.{conf,old}` lista os arquivos `.conf` e os `.old` |

Duas armadilhas:

- Dentro dos colchetes, a vírgula é um caractere como outro qualquer. `c[a,o]*` também lista um arquivo chamado `c,1`. Para dizer "a ou o", escreva `[ao]`.
- Dentro das chaves não pode haver espaço. `*.{conf, old}` não é expandido e chega ao comando do jeito que foi digitado.

## Instalar e remover programas

No Ubuntu e no Debian, os programas são distribuídos em pacotes `.deb`, baixados de repositórios, que são servidores mantidos pela distribuição. Três ferramentas cuidam desses pacotes:

- o `apt`, a de uso diário, que baixa o pacote e tudo de que ele depende;
- o `aptitude`, uma alternativa ao apt que ajuda a resolver conflitos entre pacotes;
- o `dpkg`, a ferramenta de baixo nível que o apt usa por baixo. Ele instala um arquivo `.deb` que já está no computador, sem baixar dependências.

### apt

Antes de instalar qualquer coisa, atualize a lista de pacotes. Sem isso, o apt pode tentar baixar versões que já saíram do repositório.

```bash
sudo apt update
sudo apt install htop
```

| Comando | O que faz |
| --- | --- |
| `sudo apt update` | baixa a lista atualizada de pacotes disponíveis; não instala nem atualiza nada |
| `sudo apt upgrade` | atualiza os pacotes instalados para as versões da lista |
| `apt search htop` | procura pacotes pelo nome ou pela descrição (não precisa de `sudo`) |
| `sudo apt install htop` | instala o pacote e as dependências |
| `sudo apt remove htop` | remove o pacote, mas mantém os arquivos de configuração dele |
| `sudo apt purge htop` | remove o pacote e os arquivos de configuração |
| `sudo apt autoremove` | remove dependências que ficaram sem uso depois de outras remoções |
| `sudo apt clean` | apaga todos os pacotes baixados que estão no cache (`/var/cache/apt/archives`) |
| `sudo apt autoclean` | apaga do cache só os pacotes que não podem mais ser baixados, por serem versões antigas |

### aptitude

O aptitude não vem instalado no Ubuntu. Para instalá-lo e usá-lo:

```bash
sudo apt install aptitude
sudo aptitude update
sudo aptitude install nome_do_pacote
```

A diferença para o apt aparece quando há conflito de dependências. O apt para com uma mensagem de erro, enquanto o aptitude propõe uma solução, mostra o que ela faria e pergunta se você aceita:

- **s** (ou **Y**, com o sistema em inglês) aceita a solução. Leia antes de aceitar: às vezes ela remove outros pacotes ou deixa de instalar justamente o que você pediu.
- **n** recusa e pede a próxima solução.
- **q** sai sem mudar nada.

### dpkg

O dpkg serve para instalar um arquivo `.deb` baixado de um site:

```bash
sudo dpkg -i programa.deb        # instala; o mesmo que --install
sudo dpkg -r nome_do_pacote      # remove; o mesmo que --remove
```

A instalação recebe o caminho do arquivo, e a remoção recebe o nome do pacote. Como o dpkg não baixa dependências, a instalação pode falhar dizendo que falta algum pacote. Nesse caso, `sudo apt --fix-broken install` baixa o que falta e termina a instalação. Outro caminho é instalar o arquivo pelo próprio apt, que já resolve as dependências: `sudo apt install ./programa.deb`.

## Permissões

O Linux controla quem pode ler, alterar e executar cada arquivo ou diretório. Cada um tem um dono, um grupo e permissões separadas para três classes de usuários:

- o dono (`u`, de *user*);
- o grupo (`g`, de *group*), formado pelos usuários que fazem parte do grupo do arquivo;
- os outros (`o`, de *others*), que são todos os demais usuários.

### Como ler as permissões

O `ls -l` mostra as permissões no começo de cada linha:

```text
-rw-r--r-- 1 usuario grupo 1234 Jan 25 10:00 arquivo1.txt
drwxr-xr-x 2 usuario grupo 4096 Jan 25 09:00 diretorio1
```

Da esquerda para a direita, as colunas são: permissões, número de links, dono, grupo, tamanho em bytes, data da última modificação e nome.

Os dez primeiros caracteres se dividem assim, usando o `diretorio1` como exemplo:

```text
d rwx r-x r-x
│  │   │   └── outros (o)
│  │   └────── grupo (g)
│  └────────── dono (u)
└───────────── tipo
```

O primeiro caractere é o tipo:

| Caractere | Tipo |
| --- | --- |
| `-` | arquivo comum (texto, imagem, programa etc.) |
| `d` | diretório |
| `l` | link simbólico, um atalho para outro arquivo |
| `b` | dispositivo de bloco, como um disco (`/dev/sda`) |
| `c` | dispositivo de caractere, como uma porta serial (`/dev/ttyUSB0`) |
| `p` | pipe nomeado (FIFO), um canal de comunicação entre processos |
| `s` | socket |

Cada trio seguinte usa as mesmas três letras, sempre nesta ordem, e um hífen no lugar de uma letra quer dizer que aquela permissão foi negada. O significado muda um pouco entre arquivos e diretórios:

| Letra | Em arquivos | Em diretórios |
| --- | --- | --- |
| `r` (leitura) | ler o conteúdo | listar o que há dentro |
| `w` (escrita) | alterar o conteúdo | criar, renomear e apagar arquivos dentro dele |
| `x` (execução) | executar como programa ou script | entrar no diretório e acessar o que há dentro |

Em `drwxr-xrw-`, por exemplo, o objeto é um diretório. O dono tem `rwx`, o grupo tem `r-x` e os outros têm `rw-`.

### Alterar permissões com chmod

Só o dono do arquivo, ou o root (com `sudo`), pode mudar as permissões. A forma simbólica do `chmod` junta três coisas: para quem (`u`, `g`, `o`, ou `a` para todos), a operação (`+` adiciona, `-` remove, `=` define exatamente) e as permissões.

```bash
chmod +x script.sh            # adiciona execução para todos (dono, grupo e outros)
chmod u-w notas.txt           # remove a escrita do dono
chmod g+r notas.txt           # adiciona leitura para o grupo
chmod o-x script.sh           # remove a execução dos outros
chmod u=rw,go=r notas.txt     # define exatamente: dono rw-, grupo r--, outros r--
```

O dono e o grupo são trocados com o `chown`. No Ubuntu, cada usuário tem um grupo com o mesmo nome dele:

```bash
sudo chown ubuntu:ubuntu notas.txt   # dono ubuntu, grupo ubuntu
```

### Notação numérica

As permissões também podem ser escritas como números. Cada letra tem um valor, e cada classe (dono, grupo, outros) vira a soma das suas letras:

- `r` = 4
- `w` = 2
- `x` = 1

Assim, `rwx` = 4 + 2 + 1 = 7, `rw-` = 4 + 2 = 6 e `r-x` = 4 + 1 = 5. O número completo tem um dígito por classe, nesta ordem: dono, grupo e outros. `755`, por exemplo, dá `rwx` ao dono, `r-x` ao grupo e `r-x` aos outros.

```bash
chmod 755 script.sh
chmod 600 ~/.ssh/id_ed25519
```

| Número | Letras | Uso comum |
| --- | --- | --- |
| `755` | `rwxr-xr-x` | scripts, programas e diretórios: todos leem e executam, só o dono altera |
| `644` | `rw-r--r--` | arquivos comuns: todos leem, só o dono altera |
| `700` | `rwx------` | diretório ou script que só o dono usa |
| `600` | `rw-------` | arquivos sigilosos, como chaves SSH privadas |
| `666` | `rw-rw-rw-` | todos leem e escrevem; aparece nas [regras do udev](#as-opções-mode-e-group) para portas seriais |
| `660` | `rw-rw----` | dono e grupo leem e escrevem, os outros não acessam |
| `444` | `r--r--r--` | todos só leem |

Às vezes aparece um quarto dígito na frente, como em `0666` ou `2775`. Ele guarda as [permissões especiais](#permissões-especiais) e, quando vale `0`, pode ser omitido.

### Permissões especiais

Além de `r`, `w` e `x`, existem três bits especiais:

| Bit | Valor | Em arquivos executáveis | Em diretórios | No `ls -l` |
| --- | --- | --- | --- | --- |
| SUID (*set user ID*) | 4 | o programa roda com as permissões do dono do arquivo, e não de quem o executou | sem efeito no Linux | `s` no lugar do `x` do dono |
| SGID (*set group ID*) | 2 | o programa roda com as permissões do grupo do arquivo | os arquivos criados dentro herdam o grupo do diretório | `s` no lugar do `x` do grupo |
| Sticky bit | 1 | sem efeito no Linux | só o dono de cada arquivo (ou o root) pode apagá-lo ou renomeá-lo | `t` no lugar do `x` dos outros |

O próprio sistema traz exemplos dos dois casos mais comuns (o tamanho e a data mudam de uma instalação para outra):

```text
$ ls -l /usr/bin/passwd
-rwsr-xr-x 1 root root 64152 May 30  2024 /usr/bin/passwd
$ ls -ld /tmp
drwxrwxrwt 9 root root 4096 Nov 26 22:56 /tmp
```

O `passwd` tem SUID porque qualquer usuário precisa conseguir trocar a própria senha, e as senhas ficam em `/etc/shadow`, um arquivo que só o root pode alterar. O `/tmp` tem sticky bit porque todo mundo escreve nele, mas ninguém deve apagar os arquivos dos outros.

Para ligar esses bits:

```bash
chmod u+s programa                # liga o SUID
chmod g+s pasta_compartilhada     # liga o SGID
chmod +t pasta_compartilhada      # liga o sticky bit
chmod 2775 pasta_compartilhada    # SGID (2) mais rwxrwxr-x (775)
```

Cuidado com o SUID. O root não passa pelas verificações de permissão: ele lê, altera e executa qualquer coisa. Um programa do root com SUID roda como root para qualquer usuário que o execute, e, se esse programa tiver uma falha ou permitir rodar outros comandos, quem o usar ganha acesso total ao sistema. Por isso, ligue o SUID só em programas do root que realmente precisam dele, como o `passwd`.

O modelo tradicional também é pouco flexível em outro ponto: ou o usuário age como usuário comum, ou como root. Para instalar um pacote ou editar um arquivo do sistema, ele assume a identidade do root por um momento, com o `sudo`, e nesse momento pode fazer qualquer coisa, e não só o que a tarefa exigia.

### Listas de controle de acesso

O modelo tradicional só define permissões para um dono, um único grupo e "todos os outros". Para dar leitura e escrita a uma usuária que não é a dona do arquivo nem faz parte do grupo dele, sem abrir o arquivo para todo mundo, existem as ACLs (*Access Control Lists*): permissões extras para usuários e grupos específicos.

Antes de usar, confira dois pontos:

- Os comandos `setfacl` e `getfacl` vêm do pacote `acl`, que pode não estar instalado. Se o terminal disser que eles não existem, instale com `sudo apt install acl`.
- O sistema de arquivos precisa suportar ACL. O ext4, o xfs e o btrfs suportam, e nas instalações atuais a ACL já vem ativada. Pendrives formatados em FAT ou exFAT não suportam.

**Dar permissão a um usuário ou grupo.** É preciso ser o dono do arquivo ou usar `sudo`:

```bash
setfacl -m u:joana:rw arquivo.txt     # leitura e escrita para a usuária joana
setfacl -m g:equipe2:r arquivo.txt    # leitura para o grupo equipe2
```

**Ver as ACLs de um arquivo:**

```bash
getfacl arquivo.txt
```

```text
# file: arquivo.txt
# owner: aluno
# group: equipe1
user::rw-
user:joana:rw-
group::r--
mask::rw-
other::r--
```

- `user::rw-`: permissões do dono.
- `user:joana:rw-`: permissões da usuária `joana`.
- `group::r--`: permissões do grupo do arquivo.
- `mask::rw-`: o limite máximo para os usuários e grupos citados na ACL e para o grupo do arquivo. Uma permissão que não está na máscara não vale, mesmo que apareça na linha do usuário.
- `other::r--`: permissões dos outros.

**Saber se um arquivo tem ACL.** O `ls -l` mostra um `+` depois das permissões:

```text
-rw-rw-r--+ 1 aluno equipe1 1024 Jan 25 10:00 arquivo.txt
```

Repare que o trio do meio mostra `rw-`, e não o `r--` do grupo. Quando há ACL, essa posição exibe a máscara. Por isso o `ls -l` não basta para saber quem tem acesso, e o `getfacl` é o comando certo para isso.

**Remover ACLs:**

```bash
setfacl -x u:joana arquivo.txt    # remove só a entrada da joana
setfacl -b arquivo.txt            # remove todas as ACLs do arquivo
```

ACLs criadas sem planejamento viram um monte de exceções difíceis de acompanhar, justamente porque o `ls -l` não as mostra por inteiro. Em máquinas com muitos usuários, anote as ACLs que criar e o motivo de cada uma.

## Desligar com sudo sem senha

O `shutdown` normalmente exige `sudo`, que pede senha. Quando um script precisa desligar a máquina sem ninguém por perto para digitar a senha, dá para liberar só esse comando no `/etc/sudoers`, o arquivo que define quem pode usar o `sudo` e para quê.

1. Descubra o caminho completo do comando. O sudoers exige o caminho inteiro, e não só o nome:

   ```bash
   which shutdown
   ```

   No Ubuntu, a saída é `/usr/sbin/shutdown`. Se aparecer outro caminho, use-o nos passos seguintes.

2. Descubra o nome do seu usuário com `whoami`. Os exemplos abaixo usam `ubuntu`.

3. Abra o sudoers com o `visudo`:

   ```bash
   sudo visudo
   ```

   O `visudo` abre o arquivo no nano e confere a sintaxe antes de salvar. Não edite o sudoers de outro jeito: um erro de sintaxe nele pode deixar você sem acesso ao `sudo`.

4. Adicione esta linha no final do arquivo:

   ```text
   ubuntu ALL=(ALL) NOPASSWD: /usr/sbin/shutdown
   ```

   Lida da esquerda para a direita, a linha diz que o usuário `ubuntu`, em qualquer máquina (`ALL`), pode rodar como qualquer usuário (`(ALL)`), sem senha (`NOPASSWD`), o comando `/usr/sbin/shutdown`.

   Ela precisa ficar no final porque, quando várias regras valem para o mesmo usuário, o sudo aplica a última. No Ubuntu, a regra `%sudo ALL=(ALL:ALL) ALL`, que libera tudo para o grupo `sudo` mas com senha, fica no meio do arquivo. Se a sua linha vier antes dela, a senha volta a ser pedida.

5. Salve e saia (Ctrl+X, Y e Enter). Se houver erro de sintaxe, o `visudo` avisa e pergunta o que fazer; responda `e` para voltar a editar.

6. Confira a regra:

   ```bash
   sudo -l -U ubuntu
   ```

   O comando lista o que o usuário `ubuntu` pode fazer com o `sudo`. No fim da lista deve aparecer:

   ```text
       (ALL) NOPASSWD: /usr/sbin/shutdown
   ```

   A partir daí, `sudo shutdown now` desliga a máquina sem pedir senha.

## Nome fixo para dispositivos USB

Quando você conecta um conversor USB-serial, como o de um Arduino ou de um ESP32, o kernel cria um arquivo como `/dev/ttyUSB0`. O número segue a ordem em que os dispositivos são detectados. Com dois dispositivos ligados, basta desconectar um ou reiniciar a máquina para os nomes trocarem, e o programa que abria `/dev/ttyUSB0` passa a falar com o dispositivo errado.

O udev, o serviço do Linux que cria os arquivos de `/dev` quando um dispositivo aparece, resolve isso. Com uma regra escrita por você, ele cria também um link simbólico (um atalho) de nome fixo, como `/dev/arduino`, que sempre aponta para o dispositivo certo.

Placas com USB nativo aparecem como `/dev/ttyACM0` em vez de `/dev/ttyUSB0`, e as regras funcionam do mesmo jeito para elas. Para ver as portas seriais conectadas:

```bash
ls /dev/ttyUSB* /dev/ttyACM*
```

### Como o udev cria o nome fixo

```mermaid
flowchart TD
    A[Dispositivo conectado na USB] --> B["Kernel cria /dev/ttyUSB0"]
    B --> C["udev lê as regras, incluindo as de /etc/udev/rules.d"]
    C --> D{A regra combina com o dispositivo?}
    D -- Sim --> E["Cria o link /dev/arduino e aplica MODE e GROUP"]
    D -- Não --> F["Fica só /dev/ttyUSB0, com as permissões padrão"]
    E --> G["Seu programa abre /dev/arduino"]
```

Leia de cima para baixo. O kernel sempre cria o `/dev/ttyUSB0`, e a regra só acrescenta o link e ajusta as permissões (explicadas em [As opções MODE e GROUP](#as-opções-mode-e-group)). Por isso, configure o seu programa para abrir o link, `/dev/arduino`, e não o `/dev/ttyUSB0`.

### Qual atributo usar

A regra precisa de alguma característica que identifique o dispositivo, e há três opções. A escolha depende de quantos dispositivos iguais você tem:

```mermaid
flowchart TD
    A{Há mais de um dispositivo com o mesmo idVendor e idProduct?}
    A -- Não --> B[Use idVendor e idProduct]
    A -- Sim --> C{Cada um tem um número de série diferente?}
    C -- Sim --> D[Use o número de série]
    C -- Não --> E["Use a porta USB física, com KERNELS"]
```

Comece pela pergunta do topo e siga a resposta que vale para o seu caso. Cada resultado corresponde a uma das próximas seções.

- `idVendor` e `idProduct` identificam o fabricante e o modelo do conversor USB-serial. Dois conversores do mesmo modelo têm os mesmos valores.
- O número de série distingue dois aparelhos do mesmo modelo, mas nem todo conversor tem um número próprio. Os CH340, comuns em placas baratas, em geral não têm número de série, e muitos módulos CP2102 saem de fábrica com o mesmo número (como `0001`). Confira os números dos seus dispositivos antes de escolher este método.
- `KERNELS` identifica a porta USB física em que o dispositivo está ligado. Funciona com qualquer dispositivo, mas cada um precisa ficar sempre na mesma porta.

### Pelo fabricante e modelo

O exemplo cria o link `/dev/arduino` para um Arduino com o conversor HL-340.

1. Conecte o dispositivo e liste os dispositivos USB:

   ```bash
   lsusb
   ```

   A saída é parecida com esta:

   ```text
   Bus 002 Device 001: ID 1d6b:0003 Linux Foundation 3.0 root hub
   Bus 001 Device 006: ID 8087:0a2a Intel Corp.
   Bus 001 Device 004: ID 067b:2303 Prolific Technology, Inc. PL2303 Serial Port
   Bus 001 Device 007: ID 0d8c:000c C-Media Electronics, Inc. Audio Adapter
   Bus 001 Device 005: ID 1a86:7523 QinHeng Electronics HL-340 USB-Serial adapter
   Bus 001 Device 003: ID 05e3:0608 Genesys Logic, Inc. Hub
   ```

2. Ache a linha do seu dispositivo. Depois de `ID` vêm os dois valores, separados por dois-pontos: primeiro o `idVendor`, depois o `idProduct`. No exemplo (`Bus 001 Device 005`), o `idVendor` é `1a86` e o `idProduct` é `7523`. Se não souber qual é a linha, rode o `lsusb` com o dispositivo desconectado e depois conectado, e veja qual linha apareceu.

3. Crie o arquivo de regras:

   ```bash
   sudo nano /etc/udev/rules.d/99-usb-serial.rules
   ```

   O udev lê os arquivos de regras em ordem alfabética. O `99` no começo do nome faz o seu arquivo ser lido depois das regras do sistema, e assim as suas configurações prevalecem.

4. Escreva a regra com os valores encontrados no passo 2:

   ```text
   SUBSYSTEM=="tty", ATTRS{idVendor}=="1a86", ATTRS{idProduct}=="7523", MODE="0666", GROUP="dialout", SYMLINK+="arduino"
   ```

   Os itens com `==` são condições, e todas precisam ser verdadeiras para a regra valer. Os itens com `=` ou `+=` são as ações:

   - `SUBSYSTEM=="tty"` limita a regra às portas seriais.
   - `ATTRS{idVendor}` e `ATTRS{idProduct}` são o fabricante e o modelo, vindos do `lsusb`.
   - `MODE` e `GROUP` definem as permissões do dispositivo (veja [As opções MODE e GROUP](#as-opções-mode-e-group)).
   - `SYMLINK+="arduino"` cria o link `/dev/arduino`. Troque `arduino` pelo nome que quiser.

5. Salve e saia do nano (Ctrl+X, Y e Enter).

6. Recarregue as regras e aplique-as aos dispositivos já conectados:

   ```bash
   sudo udevadm control --reload-rules
   sudo udevadm trigger
   ```

   O primeiro comando faz o udev ler os arquivos de regras de novo. O segundo reaplica as regras ao que já está conectado, o que tem o mesmo efeito de desconectar e reconectar o dispositivo.

7. Confira o link:

   ```bash
   ls -l /dev/arduino
   ```

   A saída deve ser parecida com esta:

   ```text
   lrwxrwxrwx 1 root root 7 Jan 25 10:00 /dev/arduino -> ttyUSB0
   ```

   Daqui em diante, o Arduino fica acessível em `/dev/arduino`, em qualquer porta USB.

### Pelo número de série

O exemplo usa dois conversores CP210x, da Silicon Labs (`idVendor` `10c4`, `idProduct` `ea60`), comuns em placas ESP32.

Dispositivos com número de série já ganham um nome fixo do próprio sistema, em `/dev/serial/by-id/`. Esse nome é longo (algo como `usb-Silicon_Labs_CP2102_USB_to_UART_Bridge_Controller_00A1B2C3-if00-port0`), e a regra abaixo serve para ter um nome curto, escolhido por você.

1. Conecte só o primeiro dispositivo e descubra qual `ttyUSB` ele recebeu. Há dois jeitos:

   - `ls -l /dev/serial/by-id/` lista os nomes fixos do sistema e para qual `ttyUSB` cada um aponta.
   - `sudo dmesg -w` mostra as mensagens do kernel em tempo real. Com ele rodando, conecte o dispositivo e procure uma linha como `usb 1-2: cp210x converter now attached to ttyUSB0`. Saia com Ctrl+C.

2. Veja o número de série. Troque `/dev/ttyUSB0` pelo nome encontrado no passo 1:

   ```bash
   udevadm info -a -n /dev/ttyUSB0 | grep '{serial}'
   ```

   ```text
       ATTRS{serial}=="00A1B2C3"
       ATTRS{serial}=="0000:00:14.0"
   ```

   O comando percorre o dispositivo e os "pais" dele na árvore USB, por isso pode mostrar mais de uma linha. A primeira é a do conversor. Linhas com formato de endereço, como `0000:00:14.0`, são da controladora USB do computador e não servem. Anote o número do conversor, `00A1B2C3` no exemplo.

3. Desconecte o primeiro dispositivo, conecte o segundo e repita os passos 1 e 2. Como ele será o único conectado, provavelmente também vai aparecer como `/dev/ttyUSB0`. Anote o número de série dele, por exemplo `00D4E5F6`. Se os dois números forem iguais, este método não serve, e o caminho é a [porta USB física](#pela-porta-usb-física).

4. Abra o arquivo de regras. É o mesmo da seção anterior; se ele já existir, acrescente as linhas no final:

   ```bash
   sudo nano /etc/udev/rules.d/99-usb-serial.rules
   ```

5. Adicione uma regra para cada dispositivo, com os números de série anotados e o nome que cada link deve ter:

   ```text
   # Primeiro dispositivo
   SUBSYSTEM=="tty", ATTRS{idVendor}=="10c4", ATTRS{idProduct}=="ea60", ATTRS{serial}=="00A1B2C3", SYMLINK+="meu_dispositivo_A"

   # Segundo dispositivo
   SUBSYSTEM=="tty", ATTRS{idVendor}=="10c4", ATTRS{idProduct}=="ea60", ATTRS{serial}=="00D4E5F6", SYMLINK+="meu_dispositivo_B"
   ```

   As linhas que começam com `#` são comentários. Se quiser, acrescente `MODE` e `GROUP` como na seção anterior.

6. Salve, saia e recarregue as regras:

   ```bash
   sudo udevadm control --reload-rules
   sudo udevadm trigger
   ```

7. Com os dois dispositivos conectados, em quaisquer portas, confira:

   ```bash
   ls -l /dev/meu_dispositivo_*
   ```

   ```text
   lrwxrwxrwx 1 root root 7 Jan 14 20:55 /dev/meu_dispositivo_A -> ttyUSB1
   lrwxrwxrwx 1 root root 7 Jan 14 20:55 /dev/meu_dispositivo_B -> ttyUSB0
   ```

   O `ttyUSB` de cada link pode mudar a cada conexão. O que importa é que `meu_dispositivo_A` sempre aponta para o mesmo aparelho físico, e `meu_dispositivo_B` para o outro.

### Pela porta USB física

Quando os dispositivos não têm números de série diferentes, dá para identificá-los pela porta USB em que estão ligados. O kernel dá um nome a cada porta: `3-1` é a porta 1 do barramento (bus) 3. Se houver um hub no caminho, o nome cresce, e `3-1.2` é a porta 2 de um hub ligado na `3-1`.

Na regra, quem compara esse nome é o `KERNELS`. Ele procura o nome no próprio dispositivo e em todos os "pais" dele na árvore USB, e assim encontra a porta onde o conversor está ligado.

1. Veja qual porta serial o dispositivo recebeu:

   ```bash
   ls /dev/ttyUSB*
   ```

   Os passos seguintes supõem que seja `/dev/ttyUSB0`.

2. Mostre o caminho do dispositivo na árvore:

   ```bash
   udevadm info --query=path --name=/dev/ttyUSB0
   ```

   A saída é parecida com esta:

   ```text
   /devices/pci0000:00/0000:00:14.0/usb3/3-1/3-1:1.0/ttyUSB0/tty/ttyUSB0
   ```

   O comando não escreve `KERNELS` em lugar nenhum. O valor é o trecho logo depois de `usb3`:

   ```text
   /devices/.../usb3/3-1/3-1:1.0/ttyUSB0/...
                      ↑
           KERNELS=="3-1"
   ```

   O `3-1` é a porta. O `3-1:1.0`, que vem em seguida, é uma interface do dispositivo e não serve para a regra.

3. Abra o arquivo de regras e escreva a regra com esse valor:

   ```bash
   sudo nano /etc/udev/rules.d/99-usb-serial.rules
   ```

   ```text
   SUBSYSTEM=="tty", KERNELS=="3-1", SYMLINK+="ESP", MODE="0666", GROUP="dialout"
   ```

   Para a regra valer só para um modelo específico de conversor ligado nessa porta, acrescente o `idVendor` e o `idProduct`:

   ```text
   SUBSYSTEM=="tty", KERNELS=="3-1", ATTRS{idVendor}=="10c4", ATTRS{idProduct}=="ea60", SYMLINK+="ESP", MODE="0666", GROUP="dialout"
   ```

4. Salve, saia e recarregue as regras (ou desconecte e reconecte o dispositivo):

   ```bash
   sudo udevadm control --reload-rules
   sudo udevadm trigger
   ```

5. Confira:

   ```bash
   ls -l /dev/ESP
   readlink -f /dev/ESP
   ```

   O primeiro comando deve terminar em `/dev/ESP -> ttyUSB0`, e o segundo mostra o destino final, `/dev/ttyUSB0`.

Com vários dispositivos iguais, como quatro ESP32 num robô, repita os passos 1 e 2 para cada porta e crie uma regra por porta. Se as portas forem `3-1` e `3-2`, por exemplo:

```text
SUBSYSTEM=="tty", KERNELS=="3-1", SYMLINK+="ESP1", MODE="0666", GROUP="dialout"
SUBSYSTEM=="tty", KERNELS=="3-2", SYMLINK+="ESP2", MODE="0666", GROUP="dialout"
```

O link fica preso à porta, e não ao aparelho. Se um cabo mudar de porta, muda também o dispositivo que aparece em `/dev/ESP1`.

### As opções MODE e GROUP

`MODE` define as permissões do arquivo do dispositivo em `/dev`, na mesma [notação numérica](#notação-numérica) do `chmod`. `GROUP` define o grupo dono desse arquivo. As duas trabalham juntas. Numa regra com `MODE="0660"` e `GROUP="dialout"`:

- `GROUP="dialout"` faz o grupo `dialout` ser o dono do dispositivo;
- `MODE="0660"` dá leitura e escrita ao dono (o root) e ao grupo (`6`), e nada aos outros (`0`).

O resultado é que qualquer usuário do grupo `dialout` lê e escreve no dispositivo sem `sudo`, e quem não está no grupo não acessa.

Valores comuns de `MODE` para dispositivos:

| MODE | Letras | Quem acessa |
| --- | --- | --- |
| `0666` | `rw-rw-rw-` | todos os usuários leem e escrevem; é o mais simples, mas qualquer programa da máquina pode usar o dispositivo |
| `0660` | `rw-rw----` | dono e grupo leem e escrevem; os outros não acessam |
| `0600` | `rw-------` | só o dono, o root |
| `0444` | `r--r--r--` | todos só leem, e nenhum programa consegue escrever no dispositivo |

A permissão de execução (`x`) não tem uso em arquivos de dispositivo.

No caso das portas seriais, o Ubuntu já faz parte disso sozinho: as regras padrão do udev (`/usr/lib/udev/rules.d/50-udev-default.rules`) entregam `/dev/ttyUSB*` e `/dev/ttyACM*` com o grupo `dialout` e modo `0660`. Então, para usar portas seriais sem `sudo`, normalmente basta colocar o seu usuário nesse grupo:

```bash
sudo usermod -aG dialout $USER
```

O grupo novo só vale depois que você sai e entra de novo na sessão, ou reinicia a máquina. Para conferir, rode `groups` e veja se `dialout` aparece. Com `MODE="0666"` na regra, esse passo não é necessário, porque todos os usuários já têm acesso.

Os grupos mais usados em regras do udev:

| Grupo | Para que serve |
| --- | --- |
| `dialout` | portas seriais e modems, incluindo Arduino e ESP32 |
| `plugdev` | dispositivos removíveis que não são montados sozinhos, como câmeras e celulares ligados por MTP/PTP |
| `video` | webcams e placas de captura de vídeo |
| `audio` | placas e interfaces de áudio |
| `input` | dispositivos de entrada, como joysticks, gamepads e teclados especiais |
| `disk` | acesso direto a discos inteiros (`/dev/sda`). Quem está nele lê e altera qualquer dado do disco, então não coloque usuários comuns |
| `lp` | impressoras |

## Scripts Bash

Um script Bash é um arquivo de texto com uma sequência de comandos, executados um depois do outro. Tudo o que você digita no terminal pode ir para um script e faz a mesma coisa lá, e o contrário também vale.

### Criar e executar um script

1. Crie o arquivo `ola.sh` com o nano (`nano ola.sh`) e escreva:

   ```bash
   #!/bin/bash
   echo Hello there, Developers!
   ```

   A primeira linha, `#!/bin/bash`, diz ao sistema que o arquivo deve ser executado pelo Bash, e todo script Bash começa com ela. A extensão `.sh` é só uma convenção para reconhecer scripts.

2. Dê permissão de execução ao arquivo. Arquivos novos não vêm com ela, e sem ela o terminal responde `Permission denied`:

   ```bash
   chmod +x ola.sh
   ```

3. Execute o script:

   ```bash
   ./ola.sh
   ```

   Deve aparecer `Hello there, Developers!`. O `./` indica que o arquivo está no diretório atual. Sem ele, o shell procuraria `ola.sh` só nos diretórios de programas listados na variável `PATH`, e não o encontraria.

Também dá para rodar o script com `bash ola.sh`, sem o `chmod`.

### Passar parâmetros para o script

Parâmetros são os argumentos que você escreve depois do nome do script, e permitem que o mesmo script faça coisas diferentes conforme o valor recebido. Dentro do script, o primeiro parâmetro fica em `$1`, o segundo em `$2`, e assim por diante.

Este script lê o primeiro parâmetro e responde conforme o valor. Salve-o como `teclas.sh`:

```bash
#!/bin/bash

ARG1=$1
echo "Aperte 1 ou 2:"
if [ "$ARG1" == 1 ]; then
    echo "Você apertou 1"
elif [ "$ARG1" == 2 ]; then
    echo "Você apertou 2"
else
    echo "Você apertou a tecla errada!"
    echo "Aperte 1 ou 2"
fi
```

- `ARG1=$1` guarda o primeiro parâmetro na variável `ARG1`.
- `if [ "$ARG1" == 1 ]` compara o valor com `1`. As aspas em `"$ARG1"` evitam um erro quando o script roda sem parâmetro: sem elas, o teste viraria `[ == 1 ]`, e o Bash reclamaria com `unary operator expected`.
- `elif` testa a segunda condição, e `else` cobre todos os outros casos. O bloco termina em `fi`.

Dê permissão de execução e rode o script com o parâmetro depois do nome:

```bash
chmod +x teclas.sh
./teclas.sh 1
```

```text
Aperte 1 ou 2:
Você apertou 1
```

Com outro valor, como em `./teclas.sh 5`, a resposta muda:

```text
Aperte 1 ou 2:
Você apertou a tecla errada!
Aperte 1 ou 2
```

## Serviços com systemd

O systemd é o programa que inicia o Linux e gerencia os serviços, que são programas rodando em segundo plano, como o servidor SSH. Cada serviço é descrito num arquivo de unidade, com extensão `.service`, e os que você criar ficam em `/etc/systemd/system/`. Dois comandos acompanham o systemd: o `systemctl`, que inicia, para e habilita os serviços, e o `journalctl`, que mostra os logs deles.

### Criar um serviço passo a passo

O exemplo faz um programa Python, `/home/ubuntu/meu_app/main.py`, iniciar sozinho quando a máquina liga e voltar a rodar se terminar com erro.

```mermaid
flowchart TD
    A["Criar /etc/systemd/system/meu_app.service"] --> B["sudo systemctl daemon-reload"]
    B --> C["sudo systemctl enable meu_app"]
    C --> D["sudo systemctl start meu_app"]
    D --> E{"status mostra active (running)?"}
    E -- Sim --> F["Pronto: o serviço também inicia no boot"]
    E -- Não --> G["Ler o erro com journalctl -u meu_app"]
    G --> H["Corrigir o arquivo .service"]
    H --> B
```

As caixas seguem a ordem dos passos abaixo. Se o status não mostrar `active (running)`, o ramo "Não" leva aos logs e, depois da correção, de volta ao `daemon-reload`.

1. Crie o arquivo do serviço. O nome do arquivo vira o nome do serviço (`meu_app`). É preciso `sudo` porque `/etc/systemd/system` pertence ao root:

   ```bash
   sudo nano /etc/systemd/system/meu_app.service
   ```

2. Escreva o conteúdo:

   ```ini
   [Unit]
   Description=Meu aplicativo Python
   After=network.target

   [Service]
   User=ubuntu
   WorkingDirectory=/home/ubuntu/meu_app
   ExecStart=/usr/bin/python3 /home/ubuntu/meu_app/main.py
   Restart=on-failure

   [Install]
   WantedBy=multi-user.target
   ```

   O que cada linha faz:

   - `Description` é um texto curto, que aparece no `status` e nos logs.
   - `After=network.target` faz o serviço iniciar depois dos serviços de rede.
   - `User` é o usuário que roda o programa; troque `ubuntu` pelo seu. Sem essa linha, o programa roda como root.
   - `WorkingDirectory` é o diretório de trabalho do programa, onde ele procura os arquivos indicados por caminho relativo.
   - `ExecStart` é o comando que inicia o programa, sempre com caminhos completos. Confira o caminho do Python com `which python3`.
   - `Restart=on-failure` reinicia o programa se ele terminar com erro. Com `Restart=always`, ele reinicia mesmo quando termina normalmente.
   - `WantedBy=multi-user.target` faz o serviço iniciar no boot, depois do `enable` do passo 5. Outra opção comum é `default.target`.

   Comentários no arquivo `.service` precisam ficar numa linha própria, começando com `#`. O systemd não aceita comentário no fim de uma linha de configuração: em `Restart=on-failure  # ou always`, ele tenta ler `on-failure  # ou always` como valor, não entende e ignora a linha inteira.

3. Salve e saia do nano.

4. Peça ao systemd para reler os arquivos de serviço. Ele guarda as configurações na memória e só enxerga arquivos novos ou alterados depois deste comando:

   ```bash
   sudo systemctl daemon-reload
   ```

5. Habilite o serviço para iniciar no boot:

   ```bash
   sudo systemctl enable meu_app
   ```

   A saída confirma o link criado:

   ```text
   Created symlink /etc/systemd/system/multi-user.target.wants/meu_app.service → /etc/systemd/system/meu_app.service.
   ```

6. Inicie o serviço agora, sem esperar o próximo boot:

   ```bash
   sudo systemctl start meu_app
   ```

7. Confira o estado:

   ```bash
   systemctl status meu_app
   ```

   A linha que importa é a `Active`, que deve mostrar `active (running)`. A saída é parecida com esta (os valores entre colchetes variam):

   ```text
   ● meu_app.service - Meu aplicativo Python
        Loaded: loaded (/etc/systemd/system/meu_app.service; enabled; preset: enabled)
        Active: active (running) since [data e hora]
      Main PID: [PID] (python3)
         Tasks: [número de tarefas]
        Memory: [uso de memória]
           CPU: [uso de CPU]
        CGroup: /system.slice/meu_app.service
                └─[PID] /usr/bin/python3 /home/ubuntu/meu_app/main.py
   ```

   Se o terminal não voltar ao prompt sozinho, aperte `q`.

8. Acompanhe os logs do serviço. É aqui que aparecem as mensagens de erro quando ele não sobe:

   ```bash
   journalctl -u meu_app -f
   ```

   O `-f` mostra as linhas novas conforme chegam. Saia com Ctrl+C.

Para o dia a dia:

| Comando | O que faz |
| --- | --- |
| `sudo systemctl stop meu_app` | para o serviço |
| `sudo systemctl restart meu_app` | reinicia o serviço; use depois de alterar o programa |
| `sudo systemctl disable meu_app` | deixa de iniciar no boot, mas não para o serviço que está rodando |
| `systemctl status meu_app` | mostra o estado e as últimas linhas do log |

Depois de editar o arquivo `.service`, rode `sudo systemctl daemon-reload` e `sudo systemctl restart meu_app` para a mudança valer.

### Tipos de serviço

A linha `Type=`, na seção `[Service]`, diz ao systemd como saber que o serviço terminou de iniciar. Isso importa para os serviços configurados com `After=` para esperar por ele, que só começam depois desse momento. O exemplo anterior não tem `Type=`, então usa o padrão, `simple`.

#### simple (padrão)

O systemd considera o serviço iniciado logo que cria o processo do `ExecStart`, sem esperar o programa carregar. Serve para a maioria dos casos: programas que ficam rodando em primeiro plano, como um script Python com um laço infinito ou um servidor web simples.

```ini
[Service]
Type=simple
ExecStart=/usr/bin/python3 /opt/meu_servidor_web.py
Restart=on-failure
```

#### forking

É para programas antigos que se colocam sozinhos em segundo plano. O processo inicial cria um processo filho, que continua rodando como serviço, e termina. O systemd considera o serviço iniciado quando esse processo inicial termina, e precisa do `PIDFile=` para saber qual processo acompanhar depois.

```ini
[Service]
Type=forking
ExecStart=/usr/sbin/meu-db-server --daemon --config /etc/meu-db.conf
PIDFile=/run/meu-db-server.pid
```

Esse tipo é considerado legado. Se o programa tiver uma opção para rodar em primeiro plano, prefira usá-la com `Type=simple`.

#### oneshot

Serve para tarefas que fazem uma coisa e terminam, como limpar arquivos temporários ou ajustar uma configuração no boot. O systemd espera o processo terminar antes de considerar o serviço iniciado, e só então libera os serviços que esperam por ele.

Depois que a tarefa termina, o serviço volta ao estado `inactive`, e cada novo `systemctl start` roda a tarefa outra vez. Com `RemainAfterExit=yes`, ele continua `active` depois de terminar: outros serviços o enxergam como ativo, e um novo `start` não faz nada até alguém rodar `stop`.

Um serviço que limpa o cache de um aplicativo a cada boot:

```ini
[Unit]
Description=Limpar cache na inicialização

[Service]
Type=oneshot
ExecStart=/bin/sh -c 'rm -rf /var/cache/meu_app/*'

[Install]
WantedBy=multi-user.target
```

O `sh -c` está ali por causa do `*`. O systemd não expande curingas no `ExecStart`, então `ExecStart=/bin/rm -rf /var/cache/meu_app/*` procuraria um arquivo chamado literalmente `*` e não apagaria nada. Com o `sh -c`, o comando passa por um shell, que faz a expansão.

Com `RemainAfterExit`, para uma configuração de rede da qual outros serviços dependem:

```ini
[Service]
Type=oneshot
ExecStart=/usr/local/bin/configurar-rede.sh
RemainAfterExit=yes
```

#### notify

Aqui é o próprio programa que avisa ao systemd quando terminou de carregar, e só então o serviço conta como iniciado. É o tipo mais indicado para programas que demoram a ficar prontos, como os que carregam um modelo de machine learning ou se conectam a um banco de dados, porque os serviços que esperam por ele só começam quando ele está pronto de verdade. Só funciona se o programa tiver sido escrito para mandar esse aviso.

```ini
[Service]
Type=notify
ExecStart=/opt/meu_app/server
# O programa precisa chamar sd_notify(0, "READY=1") quando estiver pronto.
```

#### dbus

Usado por serviços que se registram no D-Bus, o sistema de mensagens entre programas usado pelos ambientes gráficos como GNOME e KDE. O serviço conta como iniciado quando o nome indicado em `BusName=` aparece no D-Bus.

```ini
[Service]
Type=dbus
BusName=org.meuprojeto.MeuServico
ExecStart=/usr/lib/meu-servico-dbus
```

#### Comparação

| Tipo | Quando o systemd considera o serviço iniciado | Uso típico |
| --- | --- | --- |
| `simple` | logo que o processo do `ExecStart` é criado | a maioria dos programas e scripts; é o padrão |
| `forking` | quando o processo inicial do `ExecStart` termina | programas antigos que se colocam em segundo plano; evite quando puder |
| `oneshot` | quando o processo do `ExecStart` termina com sucesso | tarefas únicas, como configuração e limpeza |
| `notify` | quando o programa avisa que está pronto | programas que demoram a carregar e foram feitos para avisar o systemd |
| `dbus` | quando o serviço registra o nome no D-Bus | serviços integrados ao D-Bus |

### Exemplo completo comentado

Este serviço roda um script Bash (`/home/ubuntu/script_bash.sh`) com variáveis de ambiente, reinício automático e saída nos logs. Para usá-lo, salve-o como `/etc/systemd/system/servico_exemplo.service` e siga os passos 4 a 8 de [Criar um serviço passo a passo](#criar-um-serviço-passo-a-passo), trocando `meu_app` por `servico_exemplo`.

```ini
[Unit]
Description=servico_exemplo
After=network-online.target outro_servico.service
Wants=network-online.target

[Service]
Type=simple
User=ubuntu
Group=ubuntu
WorkingDirectory=/home/ubuntu
Environment="HOME=/home/ubuntu"
Environment="USER=ubuntu"
Environment="DISPLAY=:0"
Environment="PYTHONUNBUFFERED=1"
Environment="TERM=xterm-256color"
ExecStart=/bin/bash /home/ubuntu/script_bash.sh
Restart=on-failure
RestartSec=10
StandardOutput=journal+console
StandardError=journal+console
ProtectHome=no
ProtectSystem=off
ReadWritePaths=/home/ubuntu/Desktop/logs

[Install]
WantedBy=multi-user.target
```

`outro_servico.service` representa um segundo serviço seu, que deve iniciar antes deste. Troque pelo nome real ou tire-o da linha `After=`. Se ele não existir, o systemd simplesmente o ignora.

#### Seção [Unit]

Metadados do serviço e a ordem em que ele inicia em relação aos outros.

| Linha | O que faz |
| --- | --- |
| `Description=servico_exemplo` | texto curto que identifica o serviço no `status` e nos logs |
| `After=network-online.target outro_servico.service` | define só a ordem: se essas unidades estiverem sendo iniciadas, este serviço espera que terminem de iniciar. Não as inicia e não exige que deem certo. O `network-online.target` é o ponto em que a rede está de fato conectada |
| `Wants=network-online.target` | pede que o `network-online.target` seja ativado também. Se ele falhar, este serviço inicia mesmo assim. A versão forte é `Requires=`: com ela, junto com `After=`, este serviço não inicia se a dependência falhar |

O `network-online.target` aparece nas duas linhas porque elas se completam: o `Wants=` garante que ele seja ativado, e o `After=` faz este serviço esperar por ele.

#### Seção [Service]

Como o serviço é executado.

| Linha | O que faz |
| --- | --- |
| `Type=simple` | o tipo padrão (veja [Tipos de serviço](#tipos-de-serviço)) |
| `User=ubuntu` | roda o script como o usuário `ubuntu` |
| `Group=ubuntu` | roda o script com o grupo principal `ubuntu` |
| `WorkingDirectory=/home/ubuntu` | o script roda como se você tivesse entrado em `/home/ubuntu` antes de executá-lo |
| `Environment="HOME=/home/ubuntu"` | define a variável `HOME`, usada por programas que procuram configurações na pasta pessoal. Com `User=` definido, o systemd já preenche `HOME` e `USER` sozinho, e esta linha e a próxima só deixam isso explícito |
| `Environment="USER=ubuntu"` | define a variável `USER` |
| `Environment="DISPLAY=:0"` | indica a tela gráfica local. Só é necessária se o script abrir janelas, como as de um visualizador |
| `Environment="PYTHONUNBUFFERED=1"` | faz o Python enviar a saída na hora, sem acumular num buffer. Sem isso, as mensagens de programas Python demoram a aparecer no `journalctl` |
| `Environment="TERM=xterm-256color"` | informa um tipo de terminal. Um serviço não roda dentro de um terminal, e alguns programas só funcionam direito, ou só usam cores, quando essa variável existe |
| `ExecStart=/bin/bash /home/ubuntu/script_bash.sh` | o comando principal, que roda o script com o Bash |
| `Restart=on-failure` | reinicia o serviço se ele terminar com erro (código de saída diferente de zero) |
| `RestartSec=10` | espera 10 segundos antes de reiniciar |
| `StandardOutput=journal+console` | manda a saída do script para o log do sistema (o journal) e para o console do sistema (`/dev/console`) |
| `StandardError=journal+console` | faz o mesmo com as mensagens de erro |
| `ProtectHome=no` | deixa `/home` acessível ao serviço. Esse já é o padrão, e a linha só o deixa explícito. Com `yes`, o serviço não enxerga `/home`; com `read-only`, só lê |
| `ProtectSystem=off` | não protege os diretórios do sistema, o que também é o padrão. Com `full`, `/usr`, `/boot` e `/etc` ficam somente leitura para o serviço; com `strict`, todo o sistema de arquivos fica somente leitura, menos `/dev`, `/proc`, `/sys` e os caminhos de `ReadWritePaths` |
| `ReadWritePaths=/home/ubuntu/Desktop/logs` | libera a escrita nesse diretório. Só faz diferença quando alguma proteção está ligada; com as duas linhas acima desligadas, não muda nada |

Para restringir o serviço de verdade, troque as linhas de proteção por `ProtectSystem=strict` e `ProtectHome=read-only`. O script continua lendo tudo, mas só escreve em `/home/ubuntu/Desktop/logs`. Teste antes: programas que gravam em outros lugares (como `/tmp` ou `~/.ros`) vão falhar até esses caminhos entrarem no `ReadWritePaths`.

#### Seção [Install]

O que acontece ao habilitar o serviço com `systemctl enable` ou desabilitá-lo com `systemctl disable`.

| Linha | O que faz |
| --- | --- |
| `WantedBy=multi-user.target` | no `systemctl enable servico_exemplo`, cria o link que faz o serviço iniciar no boot, quando o sistema chega ao modo multiusuário (o funcionamento normal, com rede e login, sem depender da interface gráfica) |

### Logs coloridos com colout

O colout pinta os trechos do texto que combinam com um padrão. Ligado ao `journalctl`, ele destaca os erros em vermelho e os avisos em amarelo, o que ajuda a achar problemas num log comprido.

O colout não está nos repositórios do Ubuntu, então o apt não o instala. A instalação é pelo pip, o instalador de pacotes Python, e muda conforme a versão do Ubuntu.

**Ubuntu 22.04 ou anterior:**

```bash
sudo apt install python3-pip
pip install colout
```

**Ubuntu 23.04 ou posterior, incluindo o 24.04.** Nessas versões, o pip se recusa a instalar programas fora de um ambiente virtual e mostra o erro `externally-managed-environment`. A saída é o pipx, que cria um ambiente separado para cada programa:

1. Instale o pipx:

   ```bash
   sudo apt update
   sudo apt install pipx
   ```

2. Coloque a pasta de programas do pipx no `PATH`, a lista de diretórios onde o shell procura comandos:

   ```bash
   pipx ensurepath
   ```

   Feche e abra o terminal (ou rode `source ~/.bashrc`) para a mudança valer.

3. Instale o colout:

   ```bash
   pipx install colout
   ```

Para ver os logs coloridos de um serviço:

```bash
journalctl -u servico_exemplo -f | colout INFO green | colout ERROR red bold | colout WARN yellow
```

O `|` (pipe) passa a saída de um comando para o seguinte. Cada `colout` recebe um padrão, uma cor e, se quiser, um estilo: no exemplo, `INFO` fica verde, `ERROR` fica vermelho e em negrito, e `WARN` fica amarelo.

## Criar um alias

Um alias é um nome curto para um comando longo. No Ubuntu, o `~/.bashrc`, lido sempre que um terminal abre, já carrega os aliases do arquivo `~/.bash_aliases` quando ele existe. Basta, então, criar esse arquivo:

1. Abra (ou crie) o arquivo na sua pasta pessoal. O nano cria o arquivo ao salvar, se ele ainda não existir:

   ```bash
   nano ~/.bash_aliases
   ```

2. Escreva um alias por linha, no formato `alias nome="comando"`:

   ```bash
   alias pharmy="ssh -X -C ubuntu@pharmy.local"
   ```

   Com esse alias, digitar `pharmy` faz o mesmo que digitar o comando `ssh` inteiro, que abre uma sessão na máquina `pharmy.local` (veja [SSH](#ssh)).

3. Salve, saia e carregue o arquivo no terminal atual. Os terminais abertos depois disso já o carregam sozinhos:

   ```bash
   source ~/.bash_aliases
   ```

4. Para conferir, rode `alias`, que lista todos os aliases ativos.

## Encerrar processos

Cada programa em execução é um processo, e cada processo tem um número de identificação, o PID.

1. Liste os processos:

   ```bash
   ps faux
   ```

   As letras são opções do `ps`. O `a` mostra os processos de todos os usuários, o `u` acrescenta colunas como usuário, CPU e memória, o `x` inclui os processos sem terminal (como os serviços) e o `f` desenha a árvore de quem iniciou quem. O PID fica na segunda coluna.

2. Para achar um processo específico, filtre a lista com o `grep`:

   ```bash
   ps faux | grep nome_do_processo
   ```

   O `|` passa a saída do `ps` para o `grep`, que mostra só as linhas com o nome procurado. Uma das linhas do resultado é o próprio `grep` e pode ser ignorada.

3. Encerre o processo pelo PID (troque `1234` pelo PID encontrado):

   ```bash
   kill 1234
   ```

   O `kill` manda um pedido de encerramento (o sinal SIGTERM), e o programa tem a chance de fechar arquivos e terminar direito. Se ele não responder, force com `kill -9 1234`, que manda o sinal SIGKILL e encerra o processo na hora, sem chance de arrumar nada. Deixe o `-9` para quando o `kill` comum não resolver.

Para encerrar pelo nome, sem procurar o PID, use `pkill nome_do_processo`. Cuidado: ele encerra todos os processos cujo nome contém esse texto.

Um processo suspenso (aquele em que você apertou Ctrl+Z) não reage ao `kill` comum na hora: o pedido de encerramento fica esperando até ele voltar a rodar. Para resolver, rode `bg` no mesmo terminal. O processo volta a rodar em segundo plano, recebe o pedido pendente e termina. O `kill -9` funciona mesmo com o processo suspenso.

## SSH

O SSH (*Secure Shell*) permite usar o terminal de outra máquina pela rede, com a comunicação criptografada. Ele funciona no modelo cliente-servidor: da sua máquina (o cliente), você entra na máquina remota (o servidor) para rodar comandos e transferir arquivos. A máquina remota precisa ter o servidor SSH instalado:

```bash
sudo apt install openssh-server
```

O formato do comando é:

```text
ssh [opções] usuario@host [comando]
```

- `usuario` é a conta na máquina remota. Sem ele, o ssh usa o mesmo nome do seu usuário local.
- `host` é o nome ou o endereço IP da máquina remota, como `192.168.1.100` ou `pharmy.local`.
- `comando` é opcional. Se informado, ele roda na máquina remota e a conexão termina logo em seguida; sem ele, você fica no terminal da máquina remota.

Exemplos:

```bash
ssh ubuntu@192.168.1.100              # abre um terminal na máquina remota
ssh ubuntu@192.168.1.100 df -h        # mostra o espaço em disco da remota e volta
ssh -p 2222 ubuntu@192.168.1.100      # conecta num servidor SSH que usa a porta 2222
ssh -X -C ubuntu@pharmy.local         # permite abrir janelas gráficas da máquina remota
```

Na primeira conexão com uma máquina, o ssh mostra a impressão digital (fingerprint) dela e pergunta `Are you sure you want to continue connecting (yes/no/[fingerprint])?`. Responda `yes`. A máquina fica registrada, e a pergunta não se repete.

Opções mais usadas:

| Opção | O que faz |
| --- | --- |
| `-p porta` | conecta numa porta diferente da padrão (22) |
| `-i arquivo` | usa o arquivo de chave privada indicado para autenticar |
| `-l usuario` | define o usuário remoto, o mesmo que escrever `usuario@` |
| `-C` | comprime os dados, o que ajuda em redes lentas |
| `-X` | encaminha a interface gráfica (X11), para abrir na sua tela as janelas de programas remotos |
| `-v` | mostra os detalhes da conexão, útil para descobrir por que ela falha |
| `-o opção=valor` | define outras configurações, como `StrictHostKeyChecking` e `UserKnownHostsFile` |

Para copiar arquivos entre as máquinas, use o `scp`, que funciona por cima do SSH:

```bash
scp notas.txt ubuntu@192.168.1.100:/home/ubuntu/     # da sua máquina para a remota
scp ubuntu@192.168.1.100:/home/ubuntu/log.txt .      # da remota para o diretório atual
```

Para encerrar a sessão e voltar à sua máquina, digite `exit`.

## Rede com nmcli

O nmcli é a linha de comando do NetworkManager, o serviço que gerencia a rede no Ubuntu Desktop. Para saber se ele está em uso na sua máquina:

```bash
nmcli general status
```

Se o comando não existir, ou disser que o NetworkManager não está rodando, esta seção não se aplica. O Ubuntu Server, por exemplo, configura a rede de outro jeito, com o netplan.

O NetworkManager guarda cada configuração de rede num perfil (em inglês, *connection*). O nome do perfil pode ser diferente do nome da rede Wi-Fi, o SSID. Os comandos que alteram perfis usam `sudo`.

### Cadastrar uma rede Wi-Fi

O jeito mais curto é listar as redes ao alcance e conectar, informando a senha. O nmcli cria um perfil com o mesmo nome da rede:

```bash
nmcli device wifi list
sudo nmcli device wifi connect "MinhaRedeWiFi" password "senha1234"
```

Para cadastrar uma rede sem conectar nela agora, crie o perfil à mão. Isso é útil quando a máquina está ligada a outra rede e você não quer derrubar a conexão atual. Troque `NOME_DO_PERFIL` pelo nome que quiser dar ao perfil, `NOME_DA_REDE` pelo SSID e `SENHA_DA_REDE` pela senha.

Rede com senha (WPA2):

```bash
sudo nmcli connection add type wifi con-name "NOME_DO_PERFIL" ssid "NOME_DA_REDE" \
  wifi-sec.key-mgmt wpa-psk wifi-sec.psk 'SENHA_DA_REDE'

sudo nmcli connection modify "NOME_DO_PERFIL" \
  connection.autoconnect yes \
  connection.autoconnect-priority 10
```

O primeiro comando cria o perfil com a senha. O segundo faz o NetworkManager conectar sozinho a essa rede quando precisar escolher uma, com prioridade 10 (veja [Prioridade entre redes](#prioridade-entre-redes)).

A senha digitada assim fica gravada em texto puro no histórico do terminal (`~/.bash_history`). Para evitar isso, leia a senha sem mostrá-la na tela e passe-a por uma variável. O resultado é o mesmo, com um passo a mais:

```bash
read -s -p "Senha: " WIFI_PASS; echo
sudo nmcli connection add type wifi con-name "NOME_DO_PERFIL" ssid "NOME_DA_REDE" \
  wifi-sec.key-mgmt wpa-psk wifi-sec.psk "$WIFI_PASS"
unset WIFI_PASS
```

Depois, rode o mesmo `connection modify` do bloco anterior.

Rede aberta (sem senha):

```bash
sudo nmcli connection add type wifi con-name "NOME_DO_PERFIL" ssid "NOME_DA_REDE"

sudo nmcli connection modify "NOME_DO_PERFIL" \
  connection.autoconnect yes \
  connection.autoconnect-priority 10
```

### Trocar de rede quando o acesso é pelo hotspot

Uma situação comum com robôs: a máquina cria a própria rede Wi-Fi (um hotspot), você entra nela por SSH e cadastra a rede nova com os comandos da seção anterior. Falta fazer a máquina trocar de rede.

Em vez de ativar o perfil novo com `sudo nmcli connection up NOME_DO_PERFIL`, desligue o hotspot e deixe o NetworkManager escolher a rede nova sozinho:

```bash
sudo nmcli connection down rede_propria
```

`rede_propria` é o nome do perfil do hotspot; confira o da sua máquina com `nmcli connection show`. Com o hotspot desligado, o NetworkManager procura os perfis com autoconnect ligado e conecta no de maior prioridade que estiver ao alcance. A sessão SSH cai assim que o hotspot sai do ar. Conecte o seu computador à rede nova e entre de novo por SSH, no endereço que a máquina recebeu nela.

Antes de desligar o hotspot, confira o nome da rede nova e a senha. O NetworkManager não religa sozinho um perfil desligado à mão, e só volta a considerá-lo depois de uma reinicialização. Se a conexão nova falhar, a máquina fica sem rede até ser reiniciada ou acessada fisicamente.

### Definir um IP fixo

Por padrão, um perfil novo usa DHCP: o roteador escolhe o endereço IP da máquina, e ele pode mudar de uma conexão para outra. Para conectar a um perfil já cadastrado com DHCP:

```bash
sudo nmcli connection up "MinhaRedeWiFi"
```

Um IP fixo é útil quando você sempre acessa a máquina pelo mesmo endereço, por exemplo por SSH. O exemplo usa o perfil `MinhaRedeWiFi`, numa rede em que o roteador é `192.168.1.1`.

1. Conecte à rede, se ainda não estiver conectado, e confirme que o perfil está ativo:

   ```bash
   sudo nmcli device wifi connect "MinhaRedeWiFi" password "senha1234"
   nmcli connection show --active
   ```

2. Descubra o endereço do roteador (o gateway). Ele aparece depois de `default via`:

   ```bash
   ip route
   ```

   ```text
   default via 192.168.1.1 dev wlan0 proto dhcp metric 600
   ```

   O nome da interface (`wlan0` no exemplo) pode ser outro, como `wlp2s0`.

3. Escolha um IP da mesma rede do roteador (no exemplo, um `192.168.1.x`) e veja se ele está livre:

   ```bash
   ping -c 3 192.168.1.100
   ```

   Se não houver resposta (`Destination Host Unreachable` ou `100% packet loss`), o endereço provavelmente está livre. Não é garantia, porque alguns aparelhos não respondem a ping. O ideal é escolher um IP fora da faixa que o roteador distribui por DHCP, que aparece na página de configuração do roteador.

4. Configure o perfil:

   ```bash
   sudo nmcli connection modify "MinhaRedeWiFi" ipv4.addresses 192.168.1.100/24
   sudo nmcli connection modify "MinhaRedeWiFi" ipv4.gateway 192.168.1.1
   sudo nmcli connection modify "MinhaRedeWiFi" ipv4.dns "8.8.8.8 8.8.4.4"
   sudo nmcli connection modify "MinhaRedeWiFi" ipv4.method manual
   ```

   - `ipv4.addresses` é o IP fixo. O `/24` corresponde à máscara de rede `255.255.255.0`, a mais comum em redes domésticas.
   - `ipv4.gateway` é o roteador, encontrado no passo 2.
   - `ipv4.dns` são os servidores que traduzem nomes de sites em endereços IP (no exemplo, os do Google).
   - `ipv4.method manual` troca o DHCP pelo IP fixo.

5. Reative o perfil para aplicar a configuração:

   ```bash
   sudo nmcli connection up "MinhaRedeWiFi"
   ```

   Rodar `up` num perfil que já está ativo reconecta com a configuração nova, sem precisar de `down` antes. Se você estiver por SSH nessa rede, o `down` derrubaria a sessão e você não conseguiria digitar o `up`. Com o `up` direto, a sessão também cai, mas a máquina já volta com o IP novo, e é só reconectar nele.

6. Confira o endereço:

   ```bash
   ip -4 addr show
   ```

   Procure `inet 192.168.1.100/24` na interface do Wi-Fi.

### Prioridade entre redes

Quando mais de uma rede cadastrada está ao alcance, o NetworkManager conecta na de maior prioridade. A prioridade padrão de um perfil é `0`.

1. Liste os perfis salvos:

   ```bash
   nmcli connection show
   ```

   ```text
   NAME             UUID                                  TYPE  DEVICE
   MinhaCasa        xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx  wifi  wlan0
   Empresa          xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx  wifi  --
   Celular          xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx  wifi  --
   ```

2. Veja a prioridade atual de um perfil:

   ```bash
   nmcli connection show "MinhaCasa" | grep connection.autoconnect-priority
   ```

3. Defina as prioridades. Quanto maior o número, maior a preferência:

   ```bash
   sudo nmcli connection modify "Empresa" connection.autoconnect-priority 100
   sudo nmcli connection modify "MinhaCasa" connection.autoconnect-priority 50
   sudo nmcli connection modify "Celular" connection.autoconnect-priority 10
   ```

   Com esses valores e as três redes ao alcance, a ordem de escolha é Empresa (100), MinhaCasa (50) e Celular (10).

4. A prioridade vale na próxima vez que o NetworkManager escolher uma rede sozinho, como ao ligar a máquina ou ao perder a conexão atual. Ele não troca de rede só porque uma de prioridade maior apareceu. Para trocar na hora, ative o perfil desejado:

   ```bash
   sudo nmcli connection up "Empresa"
   ```

   Reiniciar o NetworkManager não garante a troca, porque ele tenta manter a conexão que já estava ativa.

## Material de apoio

A pasta [Ubuntu/](Ubuntu/) guarda o Guia Foca Linux, de Gleydson Mazioli da Silva, distribuído sob a GNU Free Documentation License 1.2. A versão mais recente fica no site oficial, [guiafoca.org](http://www.guiafoca.org).

- [Ubuntu/index1.pdf](Ubuntu/index1.pdf): versão 6.02, de julho de 2020. Começa do zero, com o computador, arquivos, diretórios e os primeiros comandos.
- [Ubuntu/index2.pdf](Ubuntu/index2.pdf): versão 7.02, de julho de 2020, de nível avançado. Trata de hardware, rede e logs.
- [Ubuntu/segurança-html/index.html](Ubuntu/segurança-html/index.html): o volume sobre segurança, em HTML. No GitHub o arquivo aparece como código; para ler, abra o `index.html` no navegador a partir de uma cópia local do repositório.

O conteúdo deste README está sob a licença MIT ([LICENSE](LICENSE)). O Guia Foca mantém a licença própria.

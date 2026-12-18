# OverTheWire Bandit — Write-ups (níveis 0 a 20)

Resolução dos desafios do [Bandit](https://overthewire.org/wargames/bandit/), wargame do OverTheWire focado em Linux. O objetivo deste repositório é registrar **o raciocínio e os comandos** usados em cada nível, praticando habilidades que uso no dia a dia de um analista de SOC: navegação no terminal, busca e filtragem de arquivos, codificação/decodificação de dados, SSH, TLS e varredura de portas.

> ⚠️ **Sem senhas:** as senhas dos níveis foram omitidas e borradas nos prints de propósito. A ideia é mostrar o método, não entregar a resposta.

---

## Resumo das habilidades praticadas

| Tema | Comandos / ferramentas | Níveis |
|---|---|---|
| Acesso remoto | `ssh`, `scp`, chave privada (`-i`) | 0, 13 |
| Navegação e arquivos especiais | `ls -a`, `cd`, `cat`, `--`, caminho relativo `./` | 1–3 |
| Busca de arquivos por atributos | `find` (`-type`, `-size`, `-user`, `-group`, `! -executable`, `-exec`) | 4–6 |
| Filtragem e processamento de texto | `grep`, `sort`, `uniq -u`, `strings` | 7–9 |
| Codificação e "criptografia" simples | `base64 -d`, `tr` (ROT13) | 10–11 |
| Arquivos comprimidos e hexdump | `xxd -r`, `file`, `gunzip`, `bunzip2`, `tar` | 12 |
| Rede | `nc`, `openssl s_client`, `nmap -sV` | 14–16 |
| Comparação de arquivos | `diff` | 17 |
| Execução remota via SSH | `ssh <host> <comando>` | 18 |
| Permissões especiais e privilégio | binário setuid | 19 |

---

## Level 0 — Conexão via SSH

**Objetivo:** conectar ao servidor do jogo.

```bash
ssh -p 2220 bandit0@bandit.labs.overthewire.org
```

![00-ssh-login](prints/00-ssh-login.png)

O parâmetro `-p` define a porta (2220, e não a 22 padrão). O usuário de cada nível segue o padrão `banditN`.

---

## Level 0 → 1

**Objetivo:** a senha está no arquivo `readme`, no diretório home.

```bash
ls
cat readme | grep password
```

![00-01-readme](prints/00-01-readme.png)

Listei o diretório e usei um pipe com `grep` para exibir só a linha que contém a senha. Depois, reconectei como `bandit1`.

---

## Level 1 → 2

**Objetivo:** a senha está num arquivo chamado `-`.

```bash
cat ./-
```

![01-02-dash](prints/01-02-dash.png)

O `-` sozinho é interpretado pelo `cat` como "ler da entrada padrão". Usando o caminho relativo `./-`, o shell entende que se trata de um arquivo.

---

## Level 2 → 3

**Objetivo:** a senha está no arquivo `--spaces in this filename--`.

```bash
cat "./--spaces in this filename--"
# alternativa:
cat -- "--spaces in this filename--"
```

![02-03-spaces](prints/02-03-spaces.png)

Dois problemas no mesmo nome: os **espaços** (resolvidos com aspas) e o **`--` no início**, que seria lido como opção. O `./` resolve o segundo; outra forma é usar `--`, que avisa ao comando que tudo o que vem depois é argumento, não opção.

---

## Level 3 → 4

**Objetivo:** a senha está num arquivo oculto dentro de `inhere`.

```bash
ls -a
cd inhere
ls -a
cat -- "...Hiding-From-You"
```

![03-04-hidden](prints/03-04-hidden.png)

Arquivos que começam com `.` ficam ocultos; o `-a` mostra todos.

---

## Level 4 → 5

**Objetivo:** a senha está no único arquivo legível por humanos dentro de `inhere`.

```bash
cd inhere
find . -type f -exec file {} \; | grep -i "text"
cat -- "-file07"
```

![04-05-find-file](prints/04-05-find-file.png)

- `find . -type f` → lista só arquivos regulares a partir do diretório atual;
- `-exec file {} \;` → roda o `file` em cada resultado (`{}` é o caminho encontrado) para identificar o tipo;
- `grep -i "text"` → filtra quem é texto (ASCII), sem diferenciar maiúsculas e minúsculas.

---

## Level 5 → 6

**Objetivo:** arquivo em `inhere` que seja legível, tenha 1033 bytes e não seja executável.

```bash
cd inhere
find . -type f -size 1033c ! -executable
cat ./maybehere07/.file2
```

![05-06-find-size](prints/05-06-find-size.png)

- `-size 1033c` → o sufixo `c` indica tamanho em **bytes**;
- `! -executable` → nega a condição (não executável).

Um único arquivo atendeu a todos os critérios.

---

## Level 6 → 7

**Objetivo:** arquivo em qualquer lugar do servidor, com dono `bandit7`, grupo `bandit6` e 33 bytes.

```bash
find / -type f -size 33c -user bandit7 -group bandit6 2>/dev/null
cat /var/lib/dpkg/info/bandit7.password
```

![06-07-find-root](prints/06-07-find-root.png)
![06-07-cat](prints/06-07-cat.png)

A busca começa na raiz (`/`). Sem permissão para vários diretórios, o `find` gera muitos erros de "Permission denied"; o `2>/dev/null` descarta a saída de erro e deixa só o resultado útil.

---

## Level 7 → 8

**Objetivo:** a senha está em `data.txt`, ao lado da palavra *millionth*.

```bash
grep millionth data.txt
```

![07-08-grep](prints/07-08-grep.png)

Um `grep` direto resolve: ele devolve a linha inteira, que contém a palavra e a senha.

---

## Level 8 → 9

**Objetivo:** a senha é a única linha de `data.txt` que aparece uma única vez.

```bash
sort data.txt | uniq -u
```

![08-09-sort-uniq](prints/08-09-sort-uniq.png)

O `uniq` só compara **linhas consecutivas**, por isso é preciso ordenar antes com `sort`. O `-u` mostra apenas as linhas sem repetição.

---

## Level 9 → 10

**Objetivo:** a senha está numa das poucas strings legíveis de `data.txt`, precedida por vários `=`.

```bash
strings data.txt | grep "===="
```

![09-10-strings](prints/09-10-strings.png)

O arquivo é majoritariamente binário. O `strings` extrai só as sequências de caracteres imprimíveis e o `grep` filtra as que têm `=`.

---

## Level 10 → 11

**Objetivo:** `data.txt` contém dados em base64.

```bash
base64 -d data.txt
```

![10-11-base64](prints/10-11-base64.png)

O `-d` decodifica o conteúdo.

---

## Level 11 → 12

**Objetivo:** em `data.txt`, todas as letras foram rotacionadas em 13 posições (ROT13).

```bash
alias unrot13="tr 'N-ZA-Mn-za-m5-90-4' 'A-Za-z0-9'"
cat data.txt | unrot13
```

![11-12-rot13](prints/11-12-rot13.png)

O `tr` substitui cada caractere do primeiro conjunto pelo correspondente no segundo, desfazendo a rotação. Criei um alias para reaproveitar o comando.

> Observação: ROT13 é uma **codificação**, não uma criptografia de verdade: não há chave, e qualquer um reverte.

---

## Level 12 → 13

**Objetivo:** `data.txt` é o hexdump de um arquivo comprimido várias vezes.

```bash
mkdir /tmp/<diretorio_aleatorio> && cd $_
cp ~/data.txt .
xxd -r data.txt > data          # reverte o hexdump para binário
file data                       # identifica o formato atual
mv data data.gz && gunzip data.gz
file data
mv data data.bz2 && bunzip2 data.bz2
tar -xf data                    # quando o file indicar "POSIX tar archive"
# ...repetir file + descompressão até chegar em "ASCII text"
```

O ponto central é o ciclo **identificar com `file` → renomear com a extensão certa → descomprimir**, repetido até o conteúdo virar texto.

---

## Level 13 → 14

**Objetivo:** usar uma chave SSH privada para entrar como `bandit14`.

```bash
ls        # localiza sshkey.private
```

O servidor bloqueia conexões SSH para `localhost` entre os níveis. Tentei primeiro pelo próprio servidor, e a conexão falhou:

![13-14-ssh-localhost](prints/13-14-ssh-localhost.png)

Por isso, baixei a chave para minha máquina com `scp`:

```bash
scp -P 2220 bandit13@bandit.labs.overthewire.org:sshkey.private .
```

O SSH recusa chaves privadas com permissões abertas demais. Restringi o acesso ao arquivo (no Linux, `chmod 600`; no Windows, ajustando as permissões para que só o meu usuário possa ler) e conectei:

```bash
ssh -i sshkey.private -p 2220 bandit14@bandit.labs.overthewire.org
```

![13-14-login-bandit14](prints/13-14-login-bandit14.png)

> Atenção: no `scp` a porta é `-P` (maiúsculo); no `ssh` é `-p` (minúsculo).

---

## Level 14 → 15

**Objetivo:** enviar a senha atual para a porta 30000 do `localhost`.

```bash
cat /etc/bandit_pass/bandit14
nc localhost 30000
# colar a senha e pressionar Enter
```

![14-15-nc](prints/14-15-nc.png)

O `nc` (netcat) abre uma conexão TCP simples com a porta, e o serviço responde com a próxima senha.

---

## Level 15 → 16

**Objetivo:** enviar a senha atual para a porta 30001, agora usando SSL/TLS.

```bash
openssl s_client -connect localhost:30001
# colar a senha e pressionar Enter
```

![15-16-openssl-connect](prints/15-16-openssl-connect.png)
![15-16-openssl-result](prints/15-16-openssl-result.png)

O `nc` não negocia TLS. O `openssl s_client` faz o handshake e depois funciona como um cliente interativo.

---

## Level 16 → 17

**Objetivo:** entre as portas 31000–32000, achar a única que fala TLS e devolve as credenciais (as outras só ecoam o que recebem).

**1. Varredura das portas abertas e identificação de serviço:**

```bash
nmap -sV -p 31000-32000 localhost
```

- `-p 31000-32000` → limita a varredura ao intervalo pedido;
- `-sV` → detecta qual serviço e versão roda em cada porta.

![16-17-nmap](prints/16-17-nmap.png)

Resultado: 5 portas abertas. Três eram `echo` em texto puro, e duas usavam SSL (`ssl/echo` e `ssl/unknown`). A `ssl/unknown` era a candidata.

**2. Envio da senha via TLS:**

```bash
cat /etc/bandit_pass/bandit16 | openssl s_client -connect localhost:31790 -quiet
```

![16-17-openssl](prints/16-17-openssl.png)

A porta respondeu com uma **chave privada SSH** (e não com uma senha), que salvei localmente, com permissões restritas, para acessar o nível seguinte.

---

## Level 17 → 18

**Objetivo:** a senha está em `passwords.new` e é a única linha que mudou em relação a `passwords.old`.

```bash
ls
diff passwords.new passwords.old
```

![17-18-diff](prints/17-18-diff.png)

O `diff` compara os dois arquivos linha a linha. A saída `42c42` indica que a linha 42 foi alterada (*changed*). As linhas com `<` vêm do primeiro arquivo informado (`passwords.new`) e as com `>` vêm do segundo (`passwords.old`). Como o `passwords.new` foi passado primeiro, a senha é a linha marcada com `<`.

---

## Level 18 → 19

**Objetivo:** a senha está no arquivo `readme`, mas o `.bashrc` foi modificado para encerrar a sessão logo após o login via SSH.

```bash
ssh bandit18@bandit.labs.overthewire.org -p 2220 cat readme
```

![18-19-ssh-command](prints/18-19-ssh-command.png)

O `.bashrc` só é executado quando o servidor abre um **shell interativo**. Ao passar um comando no fim do `ssh`, o servidor executa só esse comando, devolve a saída e encerra a conexão, sem abrir o shell interativo. Assim, o logout forçado nunca chega a rodar.

---

## Level 19 → 20

**Objetivo:** usar o binário setuid do diretório home para ler a senha em `/etc/bandit_pass/bandit20`.

```bash
ls
./bandit20-do
./bandit20-do cat /etc/bandit_pass/bandit20
```

![19-20-setuid](prints/19-20-setuid.png)

Um binário com o bit **setuid** roda com as permissões do **dono do arquivo**, e não de quem o executa. O `bandit20-do` pertence ao `bandit20` e executa o comando recebido como argumento. Por isso, o `cat` rodou como `bandit20` e conseguiu ler um arquivo que o `bandit19` não teria permissão de abrir.

É o mesmo princípio de um vetor clássico de **escalonamento de privilégio** no Linux. Uma forma comum de procurar esses binários num sistema é:

```bash
find / -perm -4000 -type f 2>/dev/null
```

---

## Aprendizados

- **Nomes de arquivo "estranhos"** (`-`, espaços, `--`, ocultos) exigem atenção a como o shell interpreta argumentos.
- **`find` com vários filtros** é a forma mais rápida de achar um arquivo por atributos; isso vale para caçar artefatos num host comprometido.
- **Pipes** (`sort | uniq`, `strings | grep`, `cat | openssl`) resolvem em uma linha o que seriam vários passos.
- **Codificação ≠ criptografia:** base64 e ROT13 só disfarçam o dado.
- **Reconhecimento de rede:** `nmap -sV` mostra não só quais portas estão abertas, mas o que roda nelas, que é o primeiro passo antes de interagir com um serviço.
- **Chaves SSH** precisam de permissões restritas, ou o cliente se recusa a usá-las.
- **Shell interativo ≠ comando remoto:** o `.bashrc` só roda no primeiro caso, o que permite contornar um logout forçado.
- **Setuid** faz um programa rodar com o privilégio do dono; um binário setuid mal configurado é caminho direto para escalonamento de privilégio.

## Ambiente

- Cliente: Windows (terminal + OpenSSH)
- Servidor: `bandit.labs.overthewire.org`, porta 2220

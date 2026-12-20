# Ataques de Força Bruta com Medusa em Ambiente Controlado (Kali Linux + Metasploitable 2 + DVWA)

Projeto prático desenvolvido como desafio do curso de segurança ofensiva da **DIO (Digital Innovation One)**, com o objetivo de simular ataques de força bruta e uma abordagem híbrida de auditoria de credenciais (incluindo password spraying) contra serviços vulneráveis (FTP, formulário web DVWA e SMB), em um laboratório isolado, utilizando **Kali Linux** como máquina atacante e **Metasploitable 2** como alvo.

> ⚠️ **Aviso legal**: todos os testes aqui documentados foram realizados exclusivamente em um ambiente de laboratório isolado (rede *host-only*, sem acesso à internet ou a redes de terceiros), utilizando máquinas virtuais criadas especificamente para fins educacionais. Nenhuma técnica aqui descrita deve ser aplicada contra sistemas sem autorização explícita.

---

## 🎯 Objetivos

- Compreender ataques de força bruta em diferentes serviços (FTP, Web, SMB);
- Utilizar o Kali Linux e o Medusa para auditoria de segurança em ambiente controlado;
- Documentar processos técnicos de forma clara e estruturada;
- Reconhecer vulnerabilidades comuns e propor medidas de mitigação.

---

## 🖥️ Ambiente de Laboratório

| Máquina | Sistema | IP (rede host-only) | Função |
|---|---|---|---|
| Kali Linux | Kali Linux (64-bit) | `192.168.56.102` | Atacante |
| Metasploitable 2 | Linux 2.6.24 (Ubuntu) | `192.168.56.101` | Alvo (FTP, DVWA, SMB) |

**Configuração de rede:** VirtualBox, adaptador *Host-Only* (`VirtualBox Host-Only Ethernet Adapter`), isolando o laboratório de qualquer rede externa.

![Visão geral das VMs no VirtualBox](images/ambiente/00-visao-geral-virtualbox.png)
![Configuração de rede - Metasploitable](images/ambiente/01-configuracao-rede-metasploitable.png)
![Configuração de rede - Kali](images/ambiente/02-configuracao-rede-kali.png)

### Teste de conectividade

Antes de iniciar os ataques, foi validada a comunicação entre as duas VMs via `ping`:

![Teste de conectividade entre Kali e Metasploitable](images/ambiente/04-conectividade-laboratorio.png)

---

## 🔍 Reconhecimento (Nmap)

Com o alvo acessível, foi realizado um scan de portas e serviços com o Nmap para identificar os pontos de entrada:

```bash
nmap -sV -p 21,22,80,445,139 192.168.56.101
```

![Reconhecimento com Nmap](images/ambiente/05-reconhecimento-nmap.png)

**Resultado:**

| Porta | Serviço | Versão |
|---|---|---|
| 21/tcp | FTP | vsftpd 2.3.4 |
| 22/tcp | SSH | OpenSSH 4.7p1 Debian 8ubuntu1 |
| 80/tcp | HTTP | Apache httpd 2.2.8 (DVWA) |
| 139/445/tcp | SMB | Samba smbd 3.X (workgroup: WORKGROUP) |

Com os serviços mapeados, os três cenários do desafio foram definidos: **FTP**, **formulário web (DVWA)** e **SMB**.

---

## 📁 Wordlists utilizadas

As listas de usuários e senhas foram criadas diretamente no terminal da Kali, misturando tentativas erradas com a credencial real conhecida do Metasploitable 2 (`msfadmin:msfadmin`), para simular um ataque de dicionário realista (não apenas "acertar de cara"):

```bash
echo -e "user\nmsfadmin\nadmin\nroot" > users.txt
echo -e "123456\npassword\nqwerty\nmsfadmin" > pass.txt
```

![Criação das wordlists](images/ambiente/06-criacao-wordlists.png)

> As mesmas duas listas foram reaproveitadas tanto no ataque de FTP quanto no DVWA, pois já continham as duas credenciais reais necessárias (`msfadmin`/`msfadmin` para o FTP e `admin`/`password` para o DVWA) — não foi necessário criar wordlists novas para cada serviço. No repositório, elas estão salvas em [`wordlists/ftp-dvwa/`](wordlists/ftp-dvwa/), numa pasta só, já que o conteúdo é idêntico nos dois cenários.

### Metodologia: uma abordagem híbrida de auditoria de credenciais

Neste experimento, foi utilizada uma abordagem híbrida de auditoria de credenciais, combinando listas de usuários e senhas para simular diferentes padrões de tentativa de autenticação. A distribuição das tentativas entre múltiplas contas permite estudar como ataques que não concentram todas as tentativas em um único usuário podem interagir com políticas de bloqueio e monitoramento. Essa abordagem também permite comparar o comportamento de ataques de **força bruta**, **Dictionary Attack** e **Password Spraying** — técnicas que diferem na forma como distribuem as tentativas entre usuários e senhas, e que por isso produzem padrões de ruído e detecção distintos nos cenários testados a seguir.

---

## 1️⃣ Força Bruta em FTP

**Comando utilizado:**

```bash
medusa -h 192.168.56.101 -U users.txt -P pass.txt -M ftp -t 6
```

**Resultado:** o Medusa identificou a credencial válida `msfadmin:msfadmin`.

![Força bruta em FTP com Medusa](images/ftp/07-forca-bruta-ftp-medusa.png)

**Validação de acesso** (login manual confirmando a credencial encontrada):

```bash
ftp 192.168.56.101
# Username: msfadmin
# Password: msfadmin
```

![Login manual confirmado no FTP](images/ftp/07-login-ftp.png)

---

## 2️⃣ Automação de Tentativas no Formulário Web (DVWA)

Com o DVWA acessível em `http://192.168.56.101/dvwa/login.php` e o nível de segurança ajustado para **Low** (DVWA Security → Low), foi executado o ataque automatizado de login:

**Comando utilizado:**

```bash
medusa -h 192.168.56.101 -U users.txt -P pass.txt -M http \
  -m PAGE:'/dvwa/login.php' \
  -m FORM:'username=^USER^&password=^PASS^&Login=Login' \
  -m 'FAIL=Login failed' \
  -t 6
```

**Resultado:** o Medusa apontou a credencial válida `admin:password`.

![Força bruta no formulário do DVWA com Medusa](images/dvwa/08-forca-bruta-dvwa-medusa-1.png)
![Força bruta no formulário do DVWA com Medusa (continuação)](images/dvwa/08-forca-bruta-dvwa-medusa-2.png)

**Validação de acesso** (login manual na interface do DVWA):

![Tela de login do DVWA](images/dvwa/09-login-dvwa-tela.png)
![Login confirmado com sucesso no DVWA](images/dvwa/09-login-dvwa-sucesso.png)

### ⚠️ Observação técnica / Troubleshooting

Durante a execução desse teste, foi identificado um comportamento particular da ferramenta: na primeira rodada do ataque, o Medusa apresentou como "bem-sucedidas" tentativas com credenciais incorretas antes de reportar a credencial correta — ou seja, o resultado inicial não foi confiável de imediato, sendo necessário repetir o teste (por 2 vezes) até que a senha correta fosse apontada de forma consistente.

Ao investigar a causa, percebeu-se que o módulo `http` do Medusa (usado na sintaxe ensinada em aula, com as opções `PAGE:`, `FORM:` e `FAIL=` passadas separadamente) **não avalia corretamente a condição de falha de login em formulários web** — essa sintaxe é, na verdade, característica da ferramenta **Hydra**, e não a nativa do Medusa (que possui um módulo dedicado, `web-form`, com uma sintaxe própria combinando caminho, dados do formulário e condição de falha em um único parâmetro `FORM:`). Como o módulo `http` não reconheceu essas opções (confirmado pelos avisos `WARNING: Invalid method`), ele passou, em alguns momentos, a marcar tentativas erradas como bem-sucedidas (falso positivo).

Optou-se por manter a sintaxe do comando conforme apresentada no curso, documentando esse comportamento como uma limitação observada da ferramenta/sintaxe utilizada — a credencial final identificada (`admin:password`) foi validada manualmente e está correta, mas o processo de automação, nesse cenário específico, não é 100% confiável sem o ajuste para o módulo `web-form` nativo do Medusa.

Foi realizada uma pesquisa adicional sobre a sintaxe correta do módulo `web-form`, buscando entender como resolver essa inconsistência de forma definitiva. No entanto, por limitação de tempo, não foi possível dar continuidade aos testes nem validar uma solução funcional para incluir neste documento. Essa investigação fica como ponto de aprendizado a ser aprofundado futuramente.

---

## 3️⃣ Password Spraying e Abordagem Híbrida de Autenticação em SMB (com Enumeração de Usuários)

### Enumeração de usuários

Primeiro, foi realizada a enumeração de usuários do serviço SMB (Samba) rodando no alvo, usando o **enum4linux** — uma ferramenta de enumeração via protocolo SMB/RPC que lista contas do sistema, grupos, política de senha e compartilhamentos expostos.

**Comando utilizado:**

```bash
enum4linux -a 192.168.56.101 | tee enum4_output.txt
```

- `-a` → enumeração completa (usuários, grupos, política de senha, compartilhamentos, SO)
- `| tee enum4_output.txt` → exibe a saída na tela e salva simultaneamente em arquivo, para consulta posterior

**Resultado:** a ferramenta listou, via RID cycling, diversas contas reais do sistema Metasploitable 2, entre elas `msfadmin`, `user`, `postgres`, `backup`, `service`, `sys`, `daemon`, `bin`, `mail`, `sshd`, `proftpd`, `mysql`, `root` e outras contas de serviço do Unix.

![Enumeração de usuários via enum4linux](images/smb/10-enumeracao-usuarios-smb.png)

Com base nessa enumeração, foi selecionado um subconjunto realista de contas (incluindo a conta administrativa `msfadmin`, já conhecida do sistema) para compor a wordlist de usuários usada no ataque:

```bash
echo -e "user\nmsfadmin\nservice" > smb_users.txt
echo -e "password\nr12345\nWelcome123\nmsfadmin" > senhas_spray.txt
```

![Criação e conferência das wordlists do SMB](images/smb/10b-criacao-wordlists-smb.png)

> No repositório, esses dois arquivos estão salvos em [`wordlists/smb/`](wordlists/smb/).

### Password Spraying

Diferente do brute-force tradicional (muitas senhas em um usuário), o **password spraying** testa poucas senhas contra muitos usuários — técnica que gera menos ruído e tem menor chance de disparar bloqueios por tentativas excessivas.

**Comando utilizado:**

```bash
medusa -h 192.168.56.101 -U smb_users.txt -P senhas_spray.txt -M smbnt -t 2 -T 50
```

**Resultado:** credencial válida encontrada — `msfadmin:msfadmin`, com acesso administrativo confirmado (`ADMIN$ - Access Allowed`). Diferente do cenário do DVWA, o módulo `smbnt` (nativo do Medusa para SMB) avaliou corretamente cada tentativa, sem apresentar falsos positivos.

![Password spraying em SMB com Medusa](images/smb/11-password-spraying-smb.png)

### Validação de acesso

```bash
smbclient -L //192.168.56.101 -U msfadmin
```

O comando listou com sucesso os compartilhamentos do servidor, confirmando o acesso autenticado:

```
Sharename    Type    Comment
---------    ----    -------
print$       Disk    Printer Drivers
tmp          Disk    oh noes!
opt          Disk
IPC$         IPC     IPC Service (metasploitable server (Samba 3.0.20-Debian))
ADMIN$       IPC     IPC Service (metasploitable server (Samba 3.0.20-Debian))
msfadmin     Disk    Home Directories
```

![Acesso SMB confirmado via smbclient](images/smb/12-acesso-smb-confirmado.png)

---

## 📊 Resumo dos Resultados

| Serviço | Técnica | Credencial encontrada | Acesso validado |
|---|---|---|---|
| FTP (21/tcp) | Força bruta | `msfadmin:msfadmin` | ✅ |
| DVWA (80/tcp) | Automação de formulário web | `admin:password` | ✅ |
| SMB (139/445/tcp) | Password Spraying | `msfadmin:msfadmin` | ✅ (acesso admin) |

---

## 🛡️ Recomendações de Mitigação

1. **Políticas de senha forte**: eliminar credenciais padrão (`msfadmin`, `admin`/`password`) e exigir senhas complexas e únicas por serviço.
2. **Bloqueio de conta após tentativas falhas** (account lockout): implementar limite de tentativas de login com bloqueio temporário, dificultando ataques de força bruta e password spraying.
3. **Autenticação multifator (MFA)**: adicionar uma camada extra de verificação, mesmo que a senha seja comprometida.
4. **Desabilitar/restringir serviços desnecessários**: FTP e SMB antigos (como o Samba 3.0.20, vulnerável e desatualizado) expõem superfícies de ataque que podem ser eliminadas ou substituídas por protocolos mais seguros (SFTP, SMB com versões atualizadas).
5. **Monitoramento e alertas (SIEM/IDS)**: detectar padrões de múltiplas tentativas de login em curto intervalo de tempo, especialmente contra múltiplos usuários (indicativo de password spraying).
6. **Segmentação de rede**: isolar serviços administrativos (como compartilhamentos `ADMIN$`) e restringir o acesso apenas a hosts/usuários autorizados.
7. **Atualização de software**: versões antigas como Apache 2.2.8, vsftpd 2.3.4 e Samba 3.0.20 possuem vulnerabilidades conhecidas e devem ser atualizadas ou isoladas.

---

## 🧠 Aprendizados

- Entendimento prático da diferença entre **força bruta tradicional** (muitas senhas, um usuário) e **password spraying** (poucas senhas, muitos usuários), e por que o segundo é mais difícil de detectar.
- Identificação de uma limitação real de sintaxe entre ferramentas semelhantes (Medusa x Hydra), reforçando a importância de validar os resultados de ferramentas automatizadas antes de considerá-los conclusivos — nesse caso, com validação manual da credencial encontrada.
- Reconhecimento de que ambientes com serviços desatualizados e credenciais padrão (como o Metasploitable 2) representam riscos reais caso surjam em ambientes de produção.

---

## 🗂️ Estrutura do repositório

```
.
├── README.md
├── wordlists/
│   ├── ftp-dvwa/
│   │   ├── users.txt              # wordlist de usuários (FTP e DVWA)
│   │   └── pass.txt                # wordlist de senhas (FTP e DVWA)
│   └── smb/
│       ├── smb_users.txt          # wordlist de usuários (SMB, via enumeração)
│       └── senhas_spray.txt        # wordlist de senhas (SMB, password spraying)
└── images/
    ├── ambiente/                 # setup do laboratório, rede e reconhecimento
    │   ├── 00-visao-geral-virtualbox.png
    │   ├── 01-configuracao-rede-metasploitable.png
    │   ├── 01-rede-metasploitable.png
    │   ├── 02-configuracao-rede-kali.png
    │   ├── 02-rede-kali.png
    │   ├── 04-conectividade-laboratorio.png
    │   ├── 05-reconhecimento-nmap.png
    │   └── 06-criacao-wordlists.png
    ├── ftp/                      # cenário 1: força bruta em FTP
    │   ├── 07-forca-bruta-ftp-medusa.png
    │   └── 07-login-ftp.png
    ├── dvwa/                     # cenário 2: formulário web (DVWA)
    │   ├── 08-forca-bruta-dvwa-medusa-1.png
    │   ├── 08-forca-bruta-dvwa-medusa-2.png
    │   ├── 09-login-dvwa-tela.png
    │   └── 09-login-dvwa-sucesso.png
    └── smb/                      # cenário 3: password spraying em SMB
        ├── 10-enumeracao-usuarios-smb.png
        ├── 10b-criacao-wordlists-smb.png
        ├── 11-password-spraying-smb.png
        └── 12-acesso-smb-confirmado.png
```

---

## 🔗 Referências

- [Medusa – Documentação oficial](http://www.foofus.net/jmk/medusa/medusa.html)
- [Kali Linux – Site Oficial](https://www.kali.org/)
- [DVWA – Damn Vulnerable Web Application](http://www.dvwa.co.uk/)
- [Nmap – Manual Oficial](https://nmap.org/book/)

---

*Projeto desenvolvido para o desafio de segurança da [DIO - Digital Innovation One](https://www.dio.me/).*

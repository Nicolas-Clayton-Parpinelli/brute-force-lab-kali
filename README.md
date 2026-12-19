# Laboratório de ataques de força bruta com Medusa e Hydra

Laboratório de auditoria de segurança em ambiente controlado, feito como projeto final do curso de cibersegurança da DIO com o Santander. Os testes simulam ataques de força bruta e password spraying contra serviços vulneráveis e terminam com recomendações de mitigação.

> **Aviso:** todos os testes foram feitos apenas contra máquinas virtuais locais (Kali Linux e Metasploitable 2), em rede host-only. Não execute estes comandos contra sistemas que você não administra ou sem autorização por escrito.

## Ambiente

| Item | Versão / configuração |
|---|---|
| VirtualBox | 7.2.24 |
| Kali Linux | 2026.3 (kali-rolling), Debian 64 bits, 4 GB de RAM, 4 CPUs, disco de 40 GB |
| Metasploitable 2 | kernel 2.6.24-16-server, sistema de 32 bits (i686), 2 GB de RAM, 2 CPUs, disco de 8 GB |
| Rede | host-only, 192.168.56.0/24: Kali em 192.168.56.102, alvo em 192.168.56.101 |
| Medusa | 2.3 |
| Hydra | 9.7 |
| Nmap | 7.99 |

A Kali usa só o adaptador host-only, sem acesso à internet durante os testes. No VirtualBox, o Metasploitable aparece como Ubuntu (64 bits), embora o sistema seja de 32 bits.

![VM Kali no VirtualBox](images/01-virtualbox-kali.png)
![VM Metasploitable no VirtualBox](images/02-virtualbox-metasploitable.png)

IP do alvo, confirmado com `ip a` no Metasploitable:

![IP do Metasploitable](images/03-metasploitable-ip.png)

Conectividade da Kali com o alvo, confirmada com `ping -c 3 192.168.56.101`, sem perda de pacotes:

![Ping da Kali para o alvo](images/04-ping-kali-alvo.png)

## Ferramenta por cenário

| Cenário | Ferramenta | Motivo |
|---|---|---|
| Reconhecimento | nmap | identificar os serviços expostos |
| FTP | Medusa (módulo `ftp`) | o módulo testa o login diretamente |
| Formulário web (DVWA) | Hydra (`http-post-form`) | o Medusa 2.3 não suporta login por formulário (ver seção 3) |
| SMB | enum4linux (enumeração) e Medusa (módulo `smbnt`, spraying) | enumeração de usuários e spraying |
| Validação | `ftp`, navegador e `smbclient` | confirmar cada acesso manualmente |

## Estrutura do projeto

```
projeto-forca-bruta/
├── README.md
├── images/            (14 prints, citados nas seções abaixo)
├── resultados/
│   ├── enum4linux.txt
│   ├── ftp.txt
│   ├── hydra_dvwa.txt
│   ├── nmap_padrao.txt
│   ├── resultado_portas.txt
│   └── smb_spray.txt
└── wordlists/
    ├── pass.txt
    ├── senhas_sprayu.txt
    ├── smb_user.txt
    └── user.txt
```

Conteúdo das wordlists:

- `user.txt`: `user`, `admin`, `msfadmin`, `root`
- `pass.txt`: `123456`, `password`, `qwerty`, `msfadmin`
- `senhas_sprayu.txt`: `password`, `123456`, `welcome123`, `msfadmin`
- `smb_user.txt`: `user`, `msfadmin`, `service` (contas de pessoas, ver seção 4)

> **Nota sobre o `-O` do Medusa:** a opção acrescenta o resultado ao arquivo, sem apagar o conteúdo anterior. Antes de repetir um ataque, apague o arquivo de saída.

## 1. Reconhecimento (nmap)

Comandos:

```
sudo nmap -sV -oN resultados/nmap_padrao.txt 192.168.56.101
sudo nmap --privileged -sV -p- -oN resultados/resultado_portas.txt 192.168.56.101
```

Usei `sudo` nas duas varreduras para que os resultados fossem comparáveis. Com privilégio de root, o nmap usa varredura SYN; sem ele, usa conexão TCP.

- **Varredura padrão (1000 portas):** 23 portas abertas e 977 fechadas. Terminou em 16,05 segundos.
- **Varredura completa (65.535 portas, `-p-`):** 30 portas abertas e 65.505 fechadas.

A varredura completa encontrou 7 portas que a padrão não mostrou:

| Porta | Serviço | Detalhe (saída do nmap) |
|---|---|---|
| 3632 | distccd | distccd v1 ((GNU) 4.2.4, Ubuntu 4.2.4-1ubuntu4) |
| 6697 | irc | UnrealIRCd |
| 8787 | drb | Ruby DRb RMI (Ruby 1.8) |
| 39142 | java-rmi | GNU Classpath grmiregistry |
| 39164 | status | RPC #100024 |
| 40723 | mountd | RPC #100005 |
| 54528 | nlockmgr | RPC #100021 |

Serviços usados nos cenários seguintes:

- **21/tcp (FTP):** vsftpd 2.3.4
- **2121/tcp (FTP):** ProFTPD 1.3.1, não foi alvo deste teste
- **80/tcp (HTTP):** Apache 2.2.8, com o DVWA
- **139 e 445/tcp (SMB):** Samba. O nmap identificou 3.X–4.X, e o `smbclient` confirmou 3.0.20

Outros serviços expostos na varredura padrão, que mostram a superfície de ataque do alvo: telnet (23), rsh (512 a 514), NFS (2049), MySQL (3306), PostgreSQL (5432), VNC (5900), X11 (6000) e um shell root direto na porta 1524.

Prints:

![Saída da varredura padrão](images/05-nmap-padrao.png)
![Comando da varredura completa](images/06-nmap-comando-completo.png)

## 2. FTP (Medusa)

Alvo: porta 21, vsftpd 2.3.4. Comando, executado na pasta `wordlists`:

```
medusa -h 192.168.56.101 -n 21 -U user.txt -P pass.txt -M ftp -t 6 -O ~/projeto-forca-bruta/resultados/ftp.txt
```

Resultado: 16 combinações testadas (4 usuários × 4 senhas). Uma foi aceita:

```
ACCOUNT FOUND: [ftp] Host: 192.168.56.101 User: msfadmin Password: msfadmin [SUCCESS]
```

Validação manual com `ftp 192.168.56.101`, usuário `msfadmin` e senha `msfadmin`: o servidor respondeu `230 Login successful`.

Prints:

![Saída do Medusa no FTP](images/07-ftp-medusa.png)
![Login manual no FTP](images/08-ftp-validacao.png)

## 3. Formulário web (DVWA) com Hydra

**Por que não o Medusa:** o módulo `http` do Medusa 2.3 só faz autenticação HTTP padrão, a janela de usuário e senha do navegador. A ajuda do módulo (`medusa -M http -q`) lista as opções USER-AGENT, DIR, METHOD, AUTH, DOMAIN e CUSTOM-HEADER. Não existem opções para formulário (FORM, PAGE ou FAIL). Tentei usar essas opções do vídeo, e o Medusa respondeu `Invalid method`, marcando algumas tentativas como `[SUCCESS]` sem ter validado nada. Por isso usei o Hydra.

**Texto de falha:** confirmado no navegador. Ao errar a senha, aparece `Login failed` abaixo do botão Login. A requisição de login envia os campos `username`, `password` e `Login`.

Comando, executado na pasta `wordlists`:

```
hydra -L user.txt -P pass.txt 192.168.56.101 http-post-form "/dvwa/login.php:username=^USER^&password=^PASS^&Login=Login:F=Login failed" -t 6 -V -o ~/projeto-forca-bruta/resultados/hydra_dvwa.txt
```

Resultado: 16 tentativas. O acerto foi:

```
[80][http-post-form] host: 192.168.56.101   login: admin   password: password
```

Validação no navegador, em `http://192.168.56.101/dvwa/login.php`, com `admin` e `password`: o DVWA abriu a página de boas-vindas.

Prints:

![Saída do Hydra no DVWA](images/09-dvwa-hydra.png)
![Falha de login no DVWA](images/10-dvwa-falha-login.png)
![Validação no DVWA](images/11-dvwa-validacao.png)

## 4. SMB: enumeração e password spraying

**Enumeração**, com o enum4linux, sem credenciais:

```
enum4linux -a 192.168.56.101 > ~/projeto-forca-bruta/resultados/enum4linux.txt
```

Resultado: 35 contas. Entre elas há contas de sistema (como `games`, `daemon` e `mail`) e três contas de pessoas: `msfadmin`, `user` e `service`.

**Seleção das contas para o spraying:** usei as três contas de pessoas, com UID 1000 ou mais. No Samba, o RID de uma conta é igual a 2 × UID + 1000. Essas três são as únicas com RID a partir de 0xbb8 (3000), que corresponde a UID 1000. As outras 32 são contas de sistema, que normalmente não fazem login. Assim o teste fica rápido e restrito às contas que podem entrar.

Print da lista de usuários:

![Lista de usuários do enum4linux](images/12-enum4linux-usuarios.png)

**Spraying**, executado na pasta do projeto (não em `wordlists`):

```
medusa -h 192.168.56.101 -n 445 -U wordlists/smb_user.txt -P wordlists/senhas_sprayu.txt -M smbnt -t 2 -O resultados/smb_spray.txt
```

Resultado: 12 tentativas (3 contas × 4 senhas). O acerto foi:

```
ACCOUNT FOUND: [smbnt] Host: 192.168.56.101 User: msfadmin Password: msfadmin [SUCCESS (ADMIN$ - Access Allowed)]
```

Validação com `smbclient -L //192.168.56.101 -U msfadmin`, com a senha `msfadmin`. Os compartilhamentos listados foram `print$`, `tmp`, `opt`, `IPC$`, `ADMIN$` e `msfadmin` (diretórios pessoais). O servidor se identificou como Samba 3.0.20-Debian.

Prints:

![Saída do Medusa no SMB](images/13-smb-medusa.png)
![Validação no SMB](images/14-smb-validacao.png)

## Problemas encontrados e soluções

1. **Nome do módulo digitado errado.** `-M fpt` em vez de `-M ftp`. O Medusa não carregou o módulo e não fez nenhuma tentativa. Solução: conferir o nome do módulo antes de rodar.
2. **Módulo HTTP do Medusa sem suporte a formulário.** As opções `-m PAGE`, `-m FORM` e `-m FAIL` não existem na versão 2.3, e o Medusa marcou resultados falsos como `[SUCCESS]`. Solução: usar o Hydra no DVWA e confirmar o acerto no navegador.
3. **Caminho relativo errado no spraying do SMB.** Rodei o comando dentro de `wordlists`, e o Medusa não achou `wordlists/smb_user.txt` (`FATAL: Failed to open file`). Solução: rodar o comando a partir da pasta do projeto.
4. **Caracteres trocados pelo teclado (ABNT2).** Os caracteres `/`, `\`, `|`, `~` e `^` saíram errados em alguns comandos, o que quebrou caminhos e fez o `awk` falhar. Solução: usar caminhos relativos e conferir o comando com `ls` e `cat` antes de rodar.
5. **Usuário digitado errado no login manual do FTP.** Digitei um nome que não existe e recebi `530 Login incorrect`. Não era um problema do serviço. Repeti o login com `msfadmin` e recebi `230 Login successful`.
6. **Porta do FTP.** O nmap mostrou FTP na porta 21 (vsftpd 2.3.4) e na 2121 (ProFTPD 1.3.1). Solução: declarar a porta no comando (`-n 21`) e registrar o alvo no relatório.

## Mitigação

| Serviço | Falha encontrada | Recomendação |
|---|---|---|
| FTP (vsftpd 2.3.4, porta 21) | credencial padrão (`msfadmin` / `msfadmin`), versão antiga com backdoor conhecida, senha trafegando sem criptografia | senhas fortes e únicas, bloqueio após tentativas falhas, troca por SFTP, atualização do servidor |
| Formulário web (DVWA) | login sem limite de tentativas e sem segundo fator | limite de tentativas com bloqueio temporário, MFA, senhas fortes, HTTPS |
| SMB (Samba 3.0.20) | senha reutilizada (`msfadmin` também funciona no FTP), contas listadas pela enumeração anônima, compartilhamentos acessíveis com a senha | bloquear as portas 139 e 445 na borda, senhas únicas por serviço, monitorar falhas de login, restringir a enumeração anônima, atualizar o Samba |

Em geral, desative os serviços que não são necessários. No alvo, estavam expostos o telnet, o rsh, o NFS, o X11 e os bancos de dados MySQL e PostgreSQL.

## Limitações

- As listas são pequenas: 4 senhas no FTP, no DVWA e no SMB. O teste mostra o método, não a resistência real dos serviços.
- Não testei se os serviços bloqueiam a conta depois de tentativas falhas.
- O Hydra foi usado só no DVWA. O FTP e o SMB foram testados com o Medusa.

## Referências

- Kali Linux: https://www.kali.org/
- DVWA: http://www.dvwa.co.uk/
- Medusa: http://www.foofus.net/jmk/medusa/medusa.html
- Nmap: https://nmap.org/book/
- THC Hydra: https://github.com/vanhauser-thc/thc-hydra

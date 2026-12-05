# Wazuh Custom Rules

Catálogo da minha biblioteca de regras para Wazuh em servidores Linux: **83 detecções em 58 técnicas do MITRE ATT&CK**, de persistência a exfiltração, desenvolvidas e validadas em ambientes de produção.

<a href="https://cybersolution.bizbot.ia.br/#cobertura"><img src="img/matriz-attack.png" alt="Matriz MITRE ATT&CK com as técnicas cobertas pelas regras; quanto mais forte a cor, mais regras observam a técnica." width="100%"></a>

<sub>Versão interativa da matriz no portfólio: <a href="https://cybersolution.bizbot.ia.br/#cobertura">cybersolution.bizbot.ia.br</a></sub>

> **O XML das regras não é público.** Este repositório descreve o que cada regra observa. Para acesso, implementação ou consultoria, fale comigo pelo [LinkedIn](https://www.linkedin.com/in/ricardo-guedes-de-barros-580088103) ou [WhatsApp](https://wa.me/5511927416328).

## Cobertura por tática
| Tática | Técnicas | Detecções |
|---|---:|---:|
| [Execução](#execução) | 2 | 5 |
| [Persistência](#persistência) | 13 | 16 |
| [Escalada de privilégio](#escalada-de-privilégio) | 4 | 6 |
| [Evasão de defesa](#evasão-de-defesa) | 14 | 22 |
| [Acesso a credenciais](#acesso-a-credenciais) | 10 | 13 |
| [Descoberta](#descoberta) | 3 | 3 |
| [Coleta](#coleta) | 1 | 2 |
| [Comando e controle](#comando-e-controle) | 6 | 9 |
| [Exfiltração](#exfiltração) | 2 | 2 |
| [Impacto](#impacto) | 3 | 5 |
| **Total** | **58** | **83** |

### Execução

<sub>TA0002</sub>

| Detecção | O que observa | ATT&CK |
|---|---|---|
| Script executado de diretório temporário | interpretador rodando script em /tmp, /dev/shm ou caminho gravável | [T1059.004](https://attack.mitre.org/techniques/T1059/004/) Unix Shell |
| Reverse shell nativo | /dev/tcp, exec com file descriptor ou mkfifo, sem ferramenta de rede nomeada | [T1059.004](https://attack.mitre.org/techniques/T1059/004/) Unix Shell |
| Bind shell / listener | nc -l com -e, socat TCP-LISTEN com EXEC, ou interpretador com bind e accept | [T1059.004](https://attack.mitre.org/techniques/T1059/004/) Unix Shell |
| Reverse shell clássico | padrões canônicos via shell, netcat ou sockets | [T1059](https://attack.mitre.org/techniques/T1059/) Command and Scripting Interpreter |
| Reverse shell em linguagens | one-liner Python, Perl, Ruby ou PHP com socket, connect e exec | [T1059](https://attack.mitre.org/techniques/T1059/) Command and Scripting Interpreter |

### Persistência

<sub>TA0003</sub>

| Detecção | O que observa | ATT&CK |
|---|---|---|
| LD_PRELOAD / ld.so.preload | uso de LD_PRELOAD ou escrita em /etc/ld.so.preload | [T1574.006](https://attack.mitre.org/techniques/T1574/006/) Dynamic Linker Hijacking |
| Caminho injetado no ld.so.conf | diretório gravável inserido na busca de bibliotecas | [T1574.006](https://attack.mitre.org/techniques/T1574/006/) Dynamic Linker Hijacking |
| LD_PRELOAD em linha | binário envolvido em tempo de execução | [T1574.006](https://attack.mitre.org/techniques/T1574/006/) Dynamic Linker Hijacking |
| authorized_keys alterado | modificação ou acréscimo detectado pelo monitor de integridade | [T1098.004](https://attack.mitre.org/techniques/T1098/004/) SSH Authorized Keys |
| Chave SSH injetada por comando | escrita em authorized_keys ou chave pública crua na linha de comando | [T1098.004](https://attack.mitre.org/techniques/T1098/004/) SSH Authorized Keys |
| Usuário adicionado ao sudo | conta incluída em grupo administrativo | [T1098](https://attack.mitre.org/techniques/T1098/) Account Manipulation |
| Conta UID 0 ou linha :0:0: | conta privilegiada duplicada ou injetada em /etc/passwd | [T1136.001](https://attack.mitre.org/techniques/T1136/001/) Local Account |
| Serviço systemd criado | unit file novo ou habilitado em caminho de sistema | [T1543.002](https://attack.mitre.org/techniques/T1543/002/) Systemd Service |
| Daemon inesperado | processo destacado em segundo plano a partir de caminho temporário | [T1543](https://attack.mitre.org/techniques/T1543/) Create or Modify System Process |
| Persistência por cron | agendamento criado por comando ou edição direta | [T1053.003](https://attack.mitre.org/techniques/T1053/003/) Cron |
| Tarefa at / batch | agendamento único, menos vigiado que o cron | [T1053.002](https://attack.mitre.org/techniques/T1053/002/) At |
| rc.local / init.d | escrita em scripts de inicialização | [T1037.004](https://attack.mitre.org/techniques/T1037/004/) RC Scripts |
| Perfil de shell alterado | .bashrc, .bash_profile ou /etc/profile.d | [T1546.004](https://attack.mitre.org/techniques/T1546/004/) Unix Shell Configuration Modification |
| udev, dispatcher ou D-Bus | persistência disparada por evento, raramente auditada | [T1546](https://attack.mitre.org/techniques/T1546/) Event Triggered Execution |
| Web shell no web root | script gravado em diretório servido pela web, ou payload com eval/system redirecionado | [T1505.003](https://attack.mitre.org/techniques/T1505/003/) Web Shell |
| Módulo de kernel de caminho incomum | insmod ou modprobe a partir de caminho fora do padrão | [T1547.006](https://attack.mitre.org/techniques/T1547/006/) Kernel Modules and Extensions |

### Escalada de privilégio

<sub>TA0004</sub>

| Detecção | O que observa | ATT&CK |
|---|---|---|
| sudoers alterado | modificação de /etc/sudoers por utilitário de linha de comando | [T1548](https://attack.mitre.org/techniques/T1548/) Abuse Elevation Control Mechanism |
| Capability privilegiada | setcap com cap_setuid ou cap_sys_admin, que escapa de varredura de SUID | [T1548](https://attack.mitre.org/techniques/T1548/) Abuse Elevation Control Mechanism |
| SSH seguido de escalada | sessão SSH com escalada de privilégio imediata | [T1078](https://attack.mitre.org/techniques/T1078/) Valid Accounts |
| Senha do root trocada | alteração da senha da conta root nos logs do sistema | [T1078](https://attack.mitre.org/techniques/T1078/) Valid Accounts |
| Backdoor SUID em shell | bit setuid aplicado a shell ou interpretador | [T1548.001](https://attack.mitre.org/techniques/T1548/001/) Setuid and Setgid |
| Fuga de container | nsenter no PID 1, unshare com root mapeado, abuso de release_agent | [T1611](https://attack.mitre.org/techniques/T1611/) Escape to Host |

### Evasão de defesa

<sub>TA0005</sub>

| Detecção | O que observa | ATT&CK |
|---|---|---|
| Serviço de log parado | wazuh-agent, auditd ou rsyslog interrompidos | [T1562.001](https://attack.mitre.org/techniques/T1562/001/) Disable or Modify Tools |
| SELinux / AppArmor desligado | controle de acesso obrigatório desativado | [T1562.001](https://attack.mitre.org/techniques/T1562/001/) Disable or Modify Tools |
| Agente de segurança removido | Wazuh, Falco, osquery ou EDR finalizado ou desinstalado | [T1562.001](https://attack.mitre.org/techniques/T1562/001/) Disable or Modify Tools |
| Hardening do kernel desfeito | ptrace_scope, kptr_restrict ou ASLR zerados | [T1562.001](https://attack.mitre.org/techniques/T1562/001/) Disable or Modify Tools |
| Nome de daemon falso | processo com nome legítimo rodando de caminho suspeito | [T1036](https://attack.mitre.org/techniques/T1036/) Masquerading |
| Auto-renomeação via prctl | processo trocando o próprio nome | [T1036](https://attack.mitre.org/techniques/T1036/) Masquerading |
| Execução de caminho gravável | binário rodando de diretório gravável por todos | [T1036](https://attack.mitre.org/techniques/T1036/) Masquerading |
| Timestomping | touch -t, -d ou -r em arquivo sensível | [T1070.006](https://attack.mitre.org/techniques/T1070/006/) Timestomp |
| Relógio manipulado | hora forçada ou sincronização desligada | [T1070.006](https://attack.mitre.org/techniques/T1070/006/) Timestomp |
| chattr +i em caminho sensível | atributo imutável para impedir remoção | [T1222](https://attack.mitre.org/techniques/T1222/) File and Directory Permissions Modification |
| Permissão perigosa | chmod ou chown arriscado em arquivo crítico | [T1222](https://attack.mitre.org/techniques/T1222/) File and Directory Permissions Modification |
| Execução só em memória | memfd ou descritor anônimo, sem tocar o disco | [T1620](https://attack.mitre.org/techniques/T1620/) Reflective Code Loading |
| mprotect com PROT_EXEC | preparação de shellcode | [T1620](https://attack.mitre.org/techniques/T1620/) Reflective Code Loading |
| Regras do auditd apagadas | limpeza ou desativação da auditoria do kernel | [T1562.012](https://attack.mitre.org/techniques/T1562/012/) Disable or Modify Linux Audit System |
| Firewall do host desligado | iptables, nftables, ufw ou firewalld zerados ou parados | [T1562.004](https://attack.mitre.org/techniques/T1562/004/) Disable or Modify System Firewall |
| Histórico desativado | HISTFILE, HISTSIZE=0 ou history -c | [T1562.003](https://attack.mitre.org/techniques/T1562/003/) Impair Command History Logging |
| Logs e histórico apagados | truncamento ou exclusão de logs e histórico do shell | [T1070.003](https://attack.mitre.org/techniques/T1070/003/) Clear Command History |
| Journal do systemd limpo | journalctl --vacuum ou exclusão de /var/log/journal | [T1070](https://attack.mitre.org/techniques/T1070/) Indicator Removal |
| Binário renomeado | cópia de utilitário sensível para caminho fora do padrão | [T1036.003](https://attack.mitre.org/techniques/T1036/003/) Rename System Utilities |
| Base64 direto no shell | decodificação encadeada em interpretador | [T1027](https://attack.mitre.org/techniques/T1027/) Obfuscated Files or Information |
| LOLBins (GTFOBins) | binário nativo usado para abrir shell | [T1218](https://attack.mitre.org/techniques/T1218/) System Binary Proxy Execution |
| Container privilegiado | --privileged, --pid host, bind de / ou escrita no socket do Docker | [T1610](https://attack.mitre.org/techniques/T1610/) Deploy Container |

### Acesso a credenciais

<sub>TA0006</sub>

| Detecção | O que observa | ATT&CK |
|---|---|---|
| Força bruta SSH | falhas repetidas do mesmo IP em janela curta | [T1110.001](https://attack.mitre.org/techniques/T1110/001/) Password Guessing |
| Falhas SSH correlacionadas | múltiplas falhas agrupadas por origem | [T1110.001](https://attack.mitre.org/techniques/T1110/001/) Password Guessing |
| Força bruta no sudo | falhas repetidas de sudo do mesmo usuário | [T1110.001](https://attack.mitre.org/techniques/T1110/001/) Password Guessing |
| /etc/shadow lido e codificado | acesso ao arquivo de hashes seguido de codificação ou compressão | [T1003](https://attack.mitre.org/techniques/T1003/) OS Credential Dumping |
| SSH e leitura de credenciais | sessão remota seguida de leitura de arquivos de credenciais | [T1003](https://attack.mitre.org/techniques/T1003/) OS Credential Dumping |
| Ferramenta de quebra de senha | hashcat, john, hydra ou medusa no host | [T1110.002](https://attack.mitre.org/techniques/T1110/002/) Password Cracking |
| Dump de memória de processo | leitura direta da memória para extrair credenciais | [T1003.007](https://attack.mitre.org/techniques/T1003/007/) Proc Filesystem |
| Segredos em /proc/<pid>/environ | leitura de variáveis de ambiente de outro processo | [T1552](https://attack.mitre.org/techniques/T1552/) Unsecured Credentials |
| Chaves e credenciais de nuvem | ~/.ssh/id_*, ~/.aws/credentials, ~/.kube/config, ~/.git-credentials | [T1552.004](https://attack.mitre.org/techniques/T1552/004/) Private Keys |
| Acesso ao IMDS | requisição a 169.254.169.254 para roubar credencial da instância | [T1552.005](https://attack.mitre.org/techniques/T1552/005/) Cloud Instance Metadata API |
| Agente SSH e keyring | agente encaminhado, keyring GNOME/KDE ou cofres .kdbx | [T1555](https://attack.mitre.org/techniques/T1555/) Credentials from Password Stores |
| PAM alterado | edição em /etc/pam.d ou nos módulos de autenticação | [T1556.003](https://attack.mitre.org/techniques/T1556/003/) Pluggable Authentication Modules |
| Leitura direta de disco | dd if=/dev/sdX ou debugfs para contornar permissões | [T1006](https://attack.mitre.org/techniques/T1006/) Direct Volume Access |

### Descoberta

<sub>TA0007</sub>

| Detecção | O que observa | ATT&CK |
|---|---|---|
| Ferramentas de enumeração | scripts conhecidos de enumeração e escalada | [T1087](https://attack.mitre.org/techniques/T1087/) Account Discovery |
| Varredura da rede interna | scanner executado a partir do host | [T1046](https://attack.mitre.org/techniques/T1046/) Network Service Discovery |
| Descoberta encadeada | sequência de comandos nativos de reconhecimento | [T1082](https://attack.mitre.org/techniques/T1082/) System Information Discovery |

### Coleta

<sub>TA0009</sub>

| Detecção | O que observa | ATT&CK |
|---|---|---|
| Diretório sensível compactado | compressão de caminho crítico seguida de envio | [T1560](https://attack.mitre.org/techniques/T1560/) Archive Collected Data |
| Compactar e enviar juntos | compressão e transferência no mesmo comando | [T1560](https://attack.mitre.org/techniques/T1560/) Archive Collected Data |

### Comando e controle

<sub>TA0011</sub>

| Detecção | O que observa | ATT&CK |
|---|---|---|
| Download suspeito | wget ou curl em contexto suspeito | [T1105](https://attack.mitre.org/techniques/T1105/) Ingress Tool Transfer |
| Binário baixado para /tmp | arquivo externo salvo direto em diretório gravável | [T1105](https://attack.mitre.org/techniques/T1105/) Ingress Tool Transfer |
| Servidor HTTP improvisado | python -m http.server ou php -S para estagiar arquivos | [T1105](https://attack.mitre.org/techniques/T1105/) Ingress Tool Transfer |
| Túnel SSH | port forwarding local, remoto ou dinâmico | [T1572](https://attack.mitre.org/techniques/T1572/) Protocol Tunneling |
| Frameworks de túnel | Sliver, Chisel, ligolo-ng, ngrok, cloudflared | [T1572](https://attack.mitre.org/techniques/T1572/) Protocol Tunneling |
| Beaconing | requisições HTTP em cadência típica de C2 | [T1071.001](https://attack.mitre.org/techniques/T1071/001/) Web Protocols |
| Ferramenta de C2 conhecida | nome de framework de C2 na linha de comando | [T1095](https://attack.mitre.org/techniques/T1095/) Non-Application Layer Protocol |
| Tor e proxychains | torsocks, proxychains ou endereço .onion | [T1090.003](https://attack.mitre.org/techniques/T1090/003/) Multi-hop Proxy |
| IP e porta literais | ferramenta de rede chamada com IP e porta fixos | [T1571](https://attack.mitre.org/techniques/T1571/) Non-Standard Port |

### Exfiltração

<sub>TA0010</sub>

| Detecção | O que observa | ATT&CK |
|---|---|---|
| Arquivos sensíveis enviados | credenciais lidas e transferidas por utilitário de rede | [T1041](https://attack.mitre.org/techniques/T1041/) Exfiltration Over C2 Channel |
| Nuvem, paste ou DNS | upload para armazenamento externo ou dado codificado em consultas DNS | [T1567.002](https://attack.mitre.org/techniques/T1567/002/) Exfiltration to Cloud Storage |

### Impacto

<sub>TA0040</sub>

| Detecção | O que observa | ATT&CK |
|---|---|---|
| /etc/hosts alterado | redirecionamento de resolução de nomes | [T1565.001](https://attack.mitre.org/techniques/T1565/001/) Stored Data Manipulation |
| Resolver DNS alterado | edição de arquivos de resolução | [T1565.001](https://attack.mitre.org/techniques/T1565/001/) Stored Data Manipulation |
| Edição silenciosa com sed -i | arquivo crítico alterado sem editor | [T1565.001](https://attack.mitre.org/techniques/T1565/001/) Stored Data Manipulation |
| Criptografia em massa | find -exec openssl/gpg ou gpg --symmetric em lote | [T1486](https://attack.mitre.org/techniques/T1486/) Data Encrypted for Impact |
| Minerador | XMRig, pool stratum+tcp ou flags de mineração | [T1496](https://attack.mitre.org/techniques/T1496/) Resource Hijacking |

## Além do Linux

Também escrevo detecções para Google Workspace, WAF e CDN, e cofres de acesso privilegiado (PAM). Elas ficam fora deste catálogo porque dependem do ambiente de cada empresa.

---

Ricardo Guedes de Barros · [Portfólio](https://cybersolution.bizbot.ia.br) · [LinkedIn](https://www.linkedin.com/in/ricardo-guedes-de-barros-580088103)
# Simulando um Ataque de Brute Force de Senhas com Medusa e Kali Linux

## Objetivo

Este repositório documenta meu **estudo** sobre ataques de força bruta a senhas, a partir do desafio da **DIO** sobre auditoria de segurança com **Medusa** e **Kali Linux**.

O objetivo não é "invadir" sistemas, mas **entender o vetor de ataque para saber defender**: compreender como funcionam as diferentes técnicas de força bruta, quais ferramentas as executam, contra quais serviços (FTP, Web, SMB) e **quais defesas** neutralizam cada uma delas.

É uma documentação de aprendizado: reúno os conceitos, os comandos de referência e as reflexões que consolidei ao longo das aulas.

## Conceitos

Força bruta é a tentativa sistemática de descobrir uma credencial testando muitas possibilidades até acertar. Na prática, o termo cobre várias técnicas distintas, que variam na forma como geram as tentativas e no quanto são eficientes.

### Tipos de ataque

**Ataque de dicionário.** Testa senhas de uma lista pré-definida (*wordlist*), em geral formada por senhas comuns, vazadas ou prováveis para o alvo (como senhas que contém nome e aniversário por exemplo). É mais eficiente que testar combinações aleatórias.

**Força bruta pura (permutação).** Testa todas as combinações possíveis de caracteres dentro de um conjunto e um comprimento (por exemplo, todas as sequências de 1 a 6). Garante encontrar a senha se houver tempo suficiente, mas o custo cresce exponencialmente com o tamanho da senha.

**Ataque híbrido.** Combina o dicionário com transformações, aproximando-se do jeito que as pessoas realmente criam senhas:

- *Mangling rules* — aplicam mutações a cada palavra da wordlist (trocar `a` por `@`, adicionar números ou o ano no fim, alternar maiúsculas). Assim `senha` vira candidatos como `S3nha`, `senha123`, `Senha2024`.
- *Junção de listas* — combina duas ou mais wordlists (por exemplo, uma de nomes e uma de anos) para gerar candidatos como `joao1990`.

### Variações por estratégia

Além de *como* as tentativas são geradas, há duas estratégias definidas por *contra quem* e *em que ordem* elas são feitas:

**Password spraying.** Inverte a lógica da força bruta clássica: testa **uma** senha comum contra **muitos** usuários, em vez de muitas senhas contra um usuário. Isso evita o bloqueio por tentativas consecutivas, porque cada conta recebe poucas tentativas. É uma técnica mais "silenciosa".

**Credential stuffing.** Reutiliza pares usuário/senha já vazados em outros serviços, apostando que a pessoa repetiu a mesma credencial. Não é adivinhação: é o reaproveitamento de credenciais reais obtidas em vazamentos.

## Ferramentas

**Kali Linux.** Distribuição Linux voltada a testes de segurança e pentest. Já vem com centenas de ferramentas de auditoria pré-instaladas, o que a torna o ambiente padrão para estudos como este com Medusa, além de utilitários de apoio como Nmap (reconhecimento) e enum4linux (enumeração SMB).

**Medusa.** Ferramenta de força bruta de credenciais com três características centrais:

- **Paralela** — testa várias credenciais ao mesmo tempo (threads), acelerando o ataque.
- **Modular** — cada protocolo é um módulo (`-M`): `ftp`, `ssh`, `smbnt`, `web-form`, `mysql`, entre outros.
- **Rápida e leve** — foi projetada para desempenho em ataques contra múltiplos serviços e hosts.

### Por que Medusa

Existem várias ferramentas para a mesma finalidade (Hydra, Ncrack, Patator). Escolhi o Medusa por ser o foco do desafio e pela familiaridade obtida nas aulas. Na prática, cada ferramenta tem seu ponto forte:

| Ferramenta | Observação |
|---|---|
| **Medusa** | Paralela e modular; boa para brute force em serviços de rede (FTP, SMB, SSH). |
| **Hydra** | Alternativa muito popular; costuma ser mais direta para formulários web. |
| **Ncrack** | Da equipe do Nmap; otimizada para auditoria de rede em larga escala. |
| **Patator** | Flexível e scriptável; útil quando os módulos prontos não bastam. |

### Sintaxe básica do Medusa

As flags que mais aparecem neste estudo:

| Flag | Significado |
|---|---|
| `-h` | host alvo (único) |
| `-H` | arquivo com lista de hosts |
| `-u` | usuário único |
| `-U` | arquivo com lista de usuários |
| `-p` | senha única |
| `-P` | arquivo de senhas (wordlist) |
| `-M` | módulo do protocolo (ex.: `ftp`, `smbnt`, `web-form`) |
| `-t` | número de threads paralelas |

## Ambiente do laboratório

O cenário de estudo usa duas máquinas virtuais no VirtualBox, conectadas por uma rede isolada:

```
        KALI LINUX                 rede host-only              METASPLOITABLE 2
       (atacante)        <----------------------------->          (alvo)
   Medusa, Nmap, enum4linux          192.168.56.0/24       FTP, SMB, DVWA (Apache)
```

- **Kali Linux** — a máquina atacante, com as ferramentas de auditoria.
- **Metasploitable 2** — máquina deliberadamente vulnerável, criada para treino. Já traz o **DVWA** (*Damn Vulnerable Web Application*) hospedado, além de FTP e SMB expostos.
- **Rede host-only** — placa de rede configurada em cada VM como "Rede somente de hospedeiro". Isso cria uma rede interna entre as VMs, **sem acesso à internet nem à rede real**, garantia de que o tráfego de ataque nunca saia do laboratório.

Os endereços da rede `192.168.56.0/24` são apenas um exemplo de referência; os IPs reais dependem da configuração de cada máquina.

### Reconhecimento

Antes de qualquer ataque, mapeiam-se os serviços abertos no alvo com o Nmap:

```bash
nmap -sV -p 21,80,139,445 <IP_ALVO>
```

A flag `-sV` identifica a versão de cada serviço, e `-p` restringe às portas de interesse: FTP (21), HTTP/DVWA (80) e SMB (139/445). Conhecer o serviço e sua versão é o que define qual módulo do Medusa usar em seguida.

## Cenário 1 — Força bruta em FTP

O FTP é o caso mais direto: um serviço de rede que pede usuário e senha, com um módulo pronto no Medusa (`-M ftp`). Serve para entender a mecânica básica antes dos cenários mais complexos.

### Ataque contra um usuário conhecido

Quando já se conhece (ou se presume) o nome de usuário, testa-se uma wordlist de senhas contra ele:

```bash
medusa -h <IP_ALVO> -u msfadmin -P wordlists/senhas.txt -M ftp
```

Aqui `-u` fixa o usuário e `-P` percorre a lista de senhas, uma a uma, pelo módulo `ftp`.

### Ataque com listas de usuários e de senhas

Sem um usuário definido, combina-se uma lista de usuários com uma de senhas:

```bash
medusa -h <IP_ALVO> -U wordlists/usuarios.txt -P wordlists/senhas.txt -M ftp -t 4
```

O Medusa testa cada par usuário/senha das duas listas. O `-t 4` usa quatro threads em paralelo para acelerar — um valor moderado, que evita sobrecarregar o serviço a ponto de derrubá-lo.

### O que esperar

Para cada credencial correta, o Medusa marca a linha com `SUCCESS`:

```
ACCOUNT FOUND: [ftp] Host: <IP_ALVO> User: msfadmin Password: msfadmin [SUCCESS]
```

No Metasploitable 2, o par padrão `msfadmin:msfadmin` é o exemplo clássico: uma conta com senha igual ao nome de usuário, exatamente o tipo de credencial fraca que a força bruta encontra em segundos.

### Validando o acesso

Encontrada a credencial, confirma-se que ela realmente funciona conectando ao serviço:

```bash
ftp <IP_ALVO>
# Name: msfadmin
# Password: msfadmin
```

Validar o acesso é o que diferencia um "resultado de ferramenta" de uma vulnerabilidade comprovada.

## Cenário 2 — Força bruta em formulário web (DVWA)

Formulários web não têm um módulo "universal" como o FTP. Em vez de só apontar host e usuário, é preciso descrever para o Medusa **como** o formulário funciona: o caminho da página, o método HTTP, os campos enviados e a **mensagem de erro** que indica tentativa falha. O alvo aqui é a página de *brute force* do **DVWA** no nível de segurança **Low**.

### Entendendo o formulário

Inspecionando a página (DevTools do navegador, aba Rede/Network), vemos que o DVWA no nível Low envia o login por **GET**, com três campos:

```
username=<usuario>&password=<senha>&Login=Login
```

E, quando a credencial está errada, a resposta contém o texto:

```
Username and/or password incorrect.
```

Essa frase é a **string de falha**: enquanto ela aparecer, a tentativa falhou; quando ela some, a credencial funcionou.

Além disso, o DVWA só responde a quem já tem uma sessão autenticada. Por isso é preciso capturar dois valores dos cookies (DevTools, Aplicação → Cookies) e enviá-los junto: o `PHPSESSID` (identificador da sessão logada) e `security=low` (o nível de segurança ativo).

### Comando com Medusa (módulo web-form)

```bash
medusa -h <IP_ALVO> -u admin -P wordlists/senhas.txt -M web-form \
  -m FORM:"/dvwa/vulnerabilities/brute/" \
  -m FORM-DATA:"GET?username=^USER^&password=^PASS^&Login=Login" \
  -m DENY-SIGNAL:"Username and/or password incorrect." \
  -m CUSTOM-HEADER:"Cookie: security=low; PHPSESSID=SEU_COOKIE_AQUI"
```

Parte por parte:

| Parâmetro | Função |
|---|---|
| `FORM` | caminho da página que recebe o login |
| `FORM-DATA` | método (`GET`) e os campos enviados; `^USER^` e `^PASS^` são onde o Medusa injeta cada usuário e senha |
| `DENY-SIGNAL` | se a string de falha estiver presente a tentativa deu errado |
| `CUSTOM-HEADER` | envia o cookie de sessão (`PHPSESSID`) e o nível (`security=low`) |

### O que esperar

Com a credencial certa na wordlist, o Medusa aponta o acerto:

```
ACCOUNT FOUND: [web-form] Host: <IP_ALVO> User: admin Password: password [SUCCESS]
```

### Observação de aprendizado

No nível **High** do DVWA, o formulário passa a incluir um **token anti-CSRF** (`user_token`) que muda a cada requisição. Como o token válido só vem na página anterior, um ataque automatizado simples quebra — ele envia um token velho e é rejeitado. É um exemplo prático de mitigação: a mesma técnica que funciona no nível Low deixa de funcionar nesse nível de proteção.

## Cenário 3 — Password spraying em SMB

Este cenário combina duas etapas e usa uma estratégia diferente dos anteriores: em vez de muitas senhas contra um usuário, aplica **password spraying** (uma senha comum contra vários usuários). O serviço alvo é o SMB, pelo módulo `smbnt` do Medusa.

### Passo 1 — Enumeração de usuários

Em vez de adivinhar nomes de usuário, é possível descobrir os reais. O SMB mal configurado permite listar as contas do sistema de forma anônima. A ferramenta `enum4linux` automatiza isso:

```bash
enum4linux -U <IP_ALVO>
```

A flag `-U` pede a lista de usuários. A saída traz os nomes das contas existentes:

```
user:[msfadmin] rid:[0xbba]
user:[user]     rid:[0x3e9]
user:[service]  rid:[0x1f5]
user:[games]    rid:[0x3f2]
```

Esses nomes são salvos em `wordlists/usuarios.txt` para servir de entrada ao próximo passo. Essa enumeração é, por si só, uma vulnerabilidade: o atacante não precisa adivinhar quem existe.

### Passo 2 — Spraying com uma senha comum

A lógica do spraying é inverter o ataque: **uma** senha testada contra **todos** os usuários enumerados. Como cada conta recebe só uma tentativa, o ataque dificilmente dispara bloqueios por tentativas consecutivas, mais discreto que a força bruta clássica.

```bash
medusa -H wordlists/alvos.txt -U wordlists/usuarios.txt -p "user" -M smbnt
```

Aqui as flags mudam de papel em relação aos cenários anteriores:

| Flag | Função neste cenário |
|---|---|
| `-H` | arquivo de hosts alvo |
| `-U` | lista de usuários (os enumerados no passo 1) |
| `-p` | senha **única** (minúsculo) que será "borrifada" em todos |
| `-M smbnt` | módulo SMB |

### O que esperar

Se algum usuário tiver essa senha fraca, o Medusa aponta o acerto:

```
ACCOUNT FOUND: [smbnt] Host: <IP_ALVO> User: user Password: user [SUCCESS]
```

No Metasploitable 2, o par `user:user` é outro exemplo de credencial padrão trivial.

### Validando o acesso

Confirma-se o acesso listando os compartilhamentos SMB com a credencial encontrada:

```bash
smbclient -L //<IP_ALVO> -U user
```

Se a autenticação funcionar, o `smbclient` exibe a lista de compartilhamentos disponíveis, provando que a credencial dá acesso real ao serviço.

## Medidas de mitigação

O valor de reproduzir esses ataques está em enxergar a defesa, cada falha explorada acima aponta diretamente para a proteção que a defenderia.

| Falha explorada | Mitigação |
|---|---|
| **Senhas fracas e contas padrão** (`msfadmin:msfadmin`, `user:user`) | Política de senhas fortes (tamanho mínimo, complexidade), proibição de senhas padrão e verificação contra listas de senhas já vazadas. |
| **Tentativas ilimitadas** | *Rate limiting* e *account lockout* (bloqueio temporário após N falhas). Ferramentas como `fail2ban` bloqueiam o IP de origem em serviços como FTP e SSH. |
| **Formulário web sem proteção** | Token anti-CSRF por requisição (como no DVWA nível High) e CAPTCHA após algumas falhas, que quebram a automação. |
| **Autenticação de fator único** | MFA / 2FA: mesmo com a senha correta, o atacante é barrado sem o segundo fator. |
| **Enumeração de usuários** (SMB anônimo, mensagens que revelam contas) | Restringir enumeração anônima no Samba e usar mensagens de erro genéricas ("usuário ou senha inválidos"), que não revelam se o usuário existe. |
| **Serviços expostos e desatualizados** (ex.: `vsftpd 2.3.4`) | Segmentação de rede, firewall, desativar serviços legados e manter versões atualizadas; acesso administrativo apenas por VPN. |
| **Falta de monitoramento** | Registro (*logs*) e alertas para picos de falhas de login, olhando falhas **por origem**, não só por conta, para detectar password spraying. |

O ponto central é que a defesa é **em camadas**: senha forte, limite de tentativas, segundo fator e monitoramento atuam juntos. Remover qualquer uma delas reabre um dos vetores demonstrados aqui.

## Conclusão

Estudar esses cenários deixou claro alguns pontos que eu levo adiante:

- **A senha fraca continua sendo a maior vulnerabilidade.** Nenhuma técnica sofisticada é necessária quando a credencial é `msfadmin:msfadmin` ou `user:user`. A força bruta só é eficiente porque senhas previsíveis existem.
- **A técnica certa depende do alvo.** FTP tem módulo pronto; formulário web exige descrever método, campos, string de falha e sessão; SMB abre espaço para enumerar usuários antes de atacar. Entender o serviço é o que define a abordagem.
- **Password spraying mostra por que o monitoramento precisa olhar a origem.** Ao testar uma senha por usuário, ele foge dos bloqueios por tentativas consecutivas, então detectá-lo exige observar falhas por IP de origem, não só por conta.
- **Entender o ataque é pré-requisito para a defesa.** Foi reproduzindo o brute force no DVWA Low que ficou evidente *por que* o token anti-CSRF do nível High o inviabiliza. Cada mitigação fez sentido depois de ver a falha correspondente funcionando.

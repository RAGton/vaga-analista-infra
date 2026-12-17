# 🎯 ROTEIRO DE PROVA — Analista de Infraestrutura

## Windows Server + Active Directory + File Server + FortiGate (VLANs + NAT + DHCP)

**Tempo total:** 2 horas **Abordagem:** 100% GUI (prático, mostra conhecimento operacional) **Autor:** Aura (parceira técnica) para garton **Data:** 2026-10-03

## ⚠️ ANTES DE COMEÇAR (5 min)

### Mentalidade da prova

1. **Leia o cenário inteiro ANTES de mexer** — pega o contexto todo
2. **Pergunte o que NÃO está claro** — avaliador quer ver raciocínio, não "chute"
3. **Documente o que está fazendo** — fala em voz alta o que está fazendo e POR QUÊ
4. **Se errar, volta atrás** — "Vou corrigir essa parte" é melhor que deixar errado
5. **Não decore comandos, entenda o conceito** — eles trocam a GUI, o conceito fica
### Conhecimento base que cai em prova

- **O que é VLAN**: rede lógica isolada, mesmo switch físico, broadcast domains separados
- **O que é Trunk**: porta que carrega múltiplas VLANs (tag 802.1Q)
- **O que é NAT**: traduz IP privado ↔ público pra internet
- **O que é DHCP**: entrega IP automático
- **O que é DNS**: resolve nomes → IPs
- **O que é AD (Active Directory)**: banco de dados centralizado de usuários, grupos, políticas
- **O que é GPO (Group Policy)**: regras que aplicam em máquinas/usuários do domínio
- **O que é File Server**: servidor que compartilha pastas via protocolo SMB
### Glossário rápido

- **DC** = Domain Controller (servidor que roda AD DS)
- **DHCP** = Dynamic Host Configuration Protocol
- **DNS** = Domain Name System
- **NAT** = Network Address Translation
- **VLAN** = Virtual LAN
- **GPO** = Group Policy Object
- **OU** = Organizational Unit (container no AD pra organizar objetos)
- **FSMO** = Flexible Single Master Operation (roles do AD)
- **NTFS** = sistema de arquivos do Windows com permissões
- **SMB** = Server Message Block (protocolo de compartilhamento de arquivos)
- **RDP** = Remote Desktop Protocol (acesso remoto)
- **NSE** = Network Security Expert (certificação Fortinet)

# PARTE 1: WINDOWS SERVER (Active Directory + DNS + DHCP + File Server)

**Tempo estimado: 60 minutos**

## 1.1 Antes de tudo: qual é o hostname do servidor?

Antes de promover o servidor a Domain Controller, **SEMPRE**:

- Configura hostname (ex: `SRV-DC01`, `WIN-SERVER01`)
- Configura IP fixo (DHCP não pode entregar IP do DC!)
- Configura DNS apontando pra ele mesmo (127.0.0.1) ou pra outro DC

**Caminho GUI:**

Server Manager → Local Server → clique no hostname

→ Computer Name: SRV-DC01

→ Restart Later

**Configurar IP fixo:**

Control Panel → Network and Sharing Center → Ethernet → Properties

→ Internet Protocol Version 4 (TCP/IPv4) → Properties

→ IP: 192.168.1.10

→ Mask: 255.255.255.0

→ Gateway: 192.168.1.1 (será o IP do FortiGate na VLAN do server)

→ DNS: 127.0.0.1 (ele mesmo — vai rodar DNS depois)

## 1.2 Instalar a role AD DS (Active Directory Domain Services)

**Caminho GUI:**

Server Manager → Dashboard → Add Roles and Features

→ Installation Type: Role-based

→ Server Selection: seu servidor

→ Server Roles: ✅ Active Directory Domain Services

(auto-seleciona DNS)

→ Features: deixe padrão

→ Confirmation: ✅ Restart if needed

→ Install

**Depois de instalar**, vai aparecer um ⚠️ no Server Manager com uma bandeirinha:

Server Manager →旗帜 amarela → Promote this server to a domain controller

## 1.3 Promover a Domain Controller

Na tela "AD DS Configuration":

Deployment Configuration:

☑ Add a new forest

Root domain name: empresa.local  (ou empresa.com.br, mas .local é padrão de lab)

Domain Controller Options:

Forest functional level: Windows Server 2016 (ou 2019, 2022)

Domain functional level: igual

☑ Domain Name System (DNS server)

☑ Global Catalog (GC)

☐ Read only domain controller (RODC) — NÃO marcar

Directory Services Restore Mode (DSRM) password: cria uma senha forte

DNS Options:

⚠️ vai dar warning sobre delegação DNS — IGNORE (estamos criando a primeira)

Additional Options:

NetBIOS domain name: EMPRESA (auto-preenchido)

Paths:

Database folder: C:\Windows\NTDS (padrão)

Log files folder: C:\Windows\NTDS (padrão)

SYSVOL folder: C:\Windows\SYSVOL (padrão)

Review → Next → Prerequisites Check (pode demorar)

⚠️ warning sobre "Windows Server 2016 Warning" — IGNORE

→ Install

**Servidor reinicia sozinho.** Após reiniciar:

- Login agora pede `EMPRESA\Administrator`
- Senha: a mesma de antes (foi promovida pra admin do domínio)
## 1.4 Configurar DNS

**Caminho GUI:**

Server Manager → Tools → DNS

→ DC01 (seu servidor) → Forward Lookup Zones

→ empresa.local → clique direito

→ você verá registros automáticos (A records, NS, SOA)

**Criar um registro A manualmente** (pra testar):

empresa.local → New Host (A or AAAA)...

Name: fileserver

IP: 192.168.1.10

→ Add Host

**Configurar Forwarders** (DNS do servidor → DNS externo):

DNS Manager → DC01 → Properties → Forwarders → Edit

IP: 1.1.1.1, 8.8.8.8

## 1.5 Instalar e configurar DHCP

**Instalar:**

Server Manager → Add Roles and Features

→ Server Roles: ✅ DHCP Server

→ Install

**Configurar scopes** (faixas de IP por VLAN):

Server Manager → Tools → DHCP

→ dc01.empresa.local → IPv4 → clique direito

→ New Scope...

Scope Name: VLAN10-Estacoes

Start IP: 192.168.10.100

End IP: 192.168.10.200

Subnet mask: 255.255.255.0

Length: 24

Exclusions: (vazio por enquanto)

Lease duration: 8 days (padrão)

Configure DHCP Options:

☑ Yes, I want to configure these options now

Router (Default Gateway): 192.168.10.1 ← IP do FortiGate na VLAN 10

Parent domain: empresa.local

DNS Servers: 192.168.1.10 ← IP do DC (ele mesmo)

WINS: (deixe vazio)

Activate Scope: Yes

**Repetir** pra cada VLAN (VLAN20, VLAN30), mudando:

- Scope name
- Range de IP
- Gateway (será o IP do FortiGate naquela VLAN)

**Authorize o servidor DHCP** (se não autorizou):

DHCP Manager → dc01 → clique direito → Authorize

**MUITO IMPORTANTE em ambiente com VLANs:** O DHCP relay (IP helper) precisa ser configurado no FortiGate apontando pro DC. Senão o DHCP não chega nas outras VLANs.

## 1.6 Criar OUs (Unidades Organizacionais) e usuários

**Active Directory Users and Computers:**

Server Manager → Tools → Active Directory Users and Computers

→ empresa.local → clique direito

→ New → Organizational Unit

Name: Estacoes

(vai aparecer no menu lateral)

**Criar OU pra cada departamento** (organização lógica):

empresa.local

├── Estacoes

│   ├── VLAN10

│   ├── VLAN20

│   └── VLAN30

├── Servidores

├── Grupos

└── Usuarios

**Mover computador** pra OU específica:

empresa.local → Computers → arrasta o computador pra OU certa

**Criar usuário no AD:**

empresa.local → Users → clique direito → New → User

First name: João

Last name: Silva

User logon name: joao.silva

Next

Password: [forte]

☐ User must change password at next logon (ou não)

Next → Finish

**Adicionar usuário a grupo:**

User → Properties → Member Of → Add

Domain Admins (se for admin)

ou criar grupo específico (ex: G_Estacoes_VLAN10)

## 1.7 Criar GPO básica

**Group Policy Management:**

Server Manager → Tools → Group Policy Management

→ Forest: empresa.local

→ Domains → empresa.local

→ Group Policy Objects

→ clique direito → New

Name: GPO_Estacoes_Desktop

→ clique direito na GPO criada → Edit

**Configurações comuns de GPO pra desktop de estação:**

| **Configuração** | **Caminho na GPO** | **Valor** |
|---|---|---|
| **Bloquear acesso ao Painel de Controle** | User Config → Admin Templates → Control Panel | Enabled |
| **Não mostrar últimas conexões** | User Config → Admin Templates → Start Menu and Taskbar → "Do not keep history of recently opened documents" | Enabled |
| **Desabilitar USB storage** | Computer Config → Admin Templates → System → Removable Storage Access | Enabled / Deny read+write |
| **Mudar papel de parede** | User Config → Admin Templates → Desktop → Desktop Wallpaper | Enabled + caminho da imagem |
| **Forçar senha complexa** | Computer Config → Windows Settings → Security Settings → Account Policies → Password Policy | Min length 8, complexity enabled |
| **Bloquear cmd** | User Config → Admin Templates → System → "Prevent access to the command prompt" | Enabled |
| **Mapear drive de rede** | User Config → Windows Settings → Drive Maps → New → Mapped Drive | Path: \SRV-DC01\Compartilhado, Letter: H:, Reconnect: enabled |
| **Adicionar impressora** | User Config → Windows Settings → Deployed Printers | Name + path UNC |

**Linkar a GPO numa OU:**

Group Policy Management

→ clique direito na OU (ex: Estacoes/VLAN10)

→ Link an Existing GPO

→ seleciona GPO_Estacoes_Desktop

**Forçar aplicação imediata (pra teste):**

cmd (admin) → gpupdate /force

## 1.8 Criar File Server (compartilhamento)

**Criar estrutura de pastas:**

C:\

└── Compartilhado

├── Publico

│   ├── Manuais

│   └── Instaladores

├── Vendas

├── TI

└── RH

**Compartilhar pasta pela rede:**

Botão direito em "Compartilhado" → Properties

→ Sharing tab

→ Advanced Sharing

☑ Share this folder

Share name: Compartilhado$

(o $ esconde da navegação casual)

Permissions:

Everyone: Change (temporário pra teste)

→ Apply

→ Security tab (NTFS — mais importante que share!)

Edit → Add

Grupo: Domain Users

Permissions: Modify

Apply

**Tipos de permissão:**

- **Share permissions** (rede) — define quem acessa pela rede (SMB)
- **NTFS permissions** (arquivo) — define o que o user pode fazer local/remoto
- **Effective permissions** = a soma mais restritiva dos dois

**Hidden share (com $):**

- `\\SRV-DC01\Compartilhado$` — só quem sabe o nome acessa
- `\\SRV-DC01\Compartilhado` — aparece na navegação de rede

**Mapear unidade de rede via GPO** (já vimos acima em 1.7):

User Configuration

→ Preferences

→ Windows Settings

→ Drive Maps

→ New → Mapped Drive

Action: Create

Location: \\SRV-DC01\Compartilhado$

Label: H: - Compartilhado

Drive Letter: H:

☑ Reconnect

☑ Use GPO preference

## 1.9 Ingressar estação no domínio

**Na estação Windows 10/11:**

Configurações → System → About → Rename this PC (advanced)

→ Computer Name tab → Change

☑ Domain: empresa.local

→ User: EMPRESA\Administrator

→ Password: [senha do admin do domínio]

→ Welcome message: "Welcome to the domain empresa.local"

→ Restart

**OU via PowerShell** (mais rápido, mostra conhecimento):

Add-Computer -DomainName empresa.local -Credential empresa\Administrator -Restart -Force

**Após reiniciar**, o login vai pedir:

empresa\joao.silva

[senha]

# PARTE 2: FORTIGATE (VLANs + NAT + DHCP Relay + Firewall Policy)

**Tempo estimado: 45 minutos**

## 2.1 Topologia típica do lab

┌─────────────────────┐

│  Internet (modem)   │

│  200.x.x.1/24       │

└──────────┬──────────┘

│ WAN1

│

┌──────────▼──────────┐

│      FortiGate      │

│                     │

│  port1 (WAN): DHCP  │

│  port2 (LAN): trunk │

└──┬────┬────┬────┬───┘

│    │    │    │

│ 802.1Q trunk

│    │    │    │

┌──▼────▼────▼────▼───┐

│  Switch gerenciável │

│  (Cisco, HP, etc)  │

└──┬────┬────┬────┬───┘

│    │    │    │

▼    ▼    ▼    ▼

VLAN10 VLAN20 VLAN30 Servers

192.168.10.0/24

192.168.20.0/24

192.168.30.0/24

192.168.1.0/24

## 2.2 Conectar no FortiGate pela primeira vez

**Via console (cabo USB/serial):**

Username: admin

Password: (vazio - Enter)

**Via GUI (browser):**

https://192.168.1.99  (IP default de fábrica)

ou

https://<IP que o modem entregou via DHCP>

⚠️ **Erro de certificado** — clica em "Advanced" → "Proceed anyway"

## 2.3 Configurar hostname e interface WAN

**Caminho GUI:**

System → Settings → Host Name

Host name: FW-EMPRESA

→ Apply

Network → Interfaces → port1 (WAN)

Alias: WAN1

Role: WAN

Addressing mode: DHCP (ou Manual, se preferir IP fixo do modem)

Administrative Access:

☑ PING

☑ HTTPS

☑ SSH

→ OK

## 2.4 Criar VLANs (sub-interfaces em port2 = trunk)

**Network → Interfaces → Create New → Interface**

Name: VLAN10

Type: VLAN

Interface: port2

VLAN ID: 10

Role: LAN

Addressing mode: Manual

IP/Netmask: 192.168.10.1/24

Administrative Access:

☑ PING

☑ HTTPS

☑ SSH

→ OK

**Repetir pra cada VLAN:**

| **Nome** | **VLAN ID** | **IP/Netmask** | **Role** |
|---|---|---|---|
| VLAN10 | 10 | 192.168.10.1/24 | LAN |
| VLAN20 | 20 | 192.168.20.1/24 | LAN |
| VLAN30 | 30 | 192.168.30.1/24 | LAN |
| Servers | 40 | 192.168.1.1/24 | LAN |

**A interface pai (port2) deve ficar como trunk** sem IP:

Network → Interfaces → port2

Role: undefined (sem IP — só transporta VLANs)

ou Role: LAN com um IP de management

## 2.5 Criar objetos de endereço (Address Objects)

**Policy & Objects → Addresses → Create New**

Name: VLAN10-Subnet

Type: Subnet

IP/Netmask: 192.168.10.0/24

Interface: VLAN10

→ OK

**Repetir pra cada subnet.** Isso facilita MUITO as policies.

## 2.6 DHCP Relay (pra entregar IP nas VLANs)

**Por que DHCP Relay?** O servidor DHCP (DC) está na VLAN Servers (192.168.1.10). As VLANs não recebem DHCP direto — o FortiGate **encaminha** (relay) os pedidos pro DC.

**Network → Interfaces → VLAN10 → DHCP Server**

Mode: Relay

Type: Relay

DHCP Server IP: 192.168.1.10

**Repetir** pra cada VLAN (VLAN20, VLAN30), sempre apontando pro `192.168.1.10`.

## 2.7 Firewall Policies (regras de tráfego)

**Policy & Objects → Firewall Policy → Create New**

### Policy 1: VLANs → Internet (saída)

Name: VLANs-to-Internet

Incoming Interface: VLAN10

Outgoing Interface: port1 (WAN)

Source: VLAN10-Subnet, VLAN20-Subnet, VLAN30-Subnet

Destination: all

Schedule: always

Service: ALL

Action: ACCEPT

NAT: ☑ Enable NAT

IP Pool: (deixe vazio pra usar IP da WAN)

Logging Options: ☑ Log Allowed Traffic (só pra debug, desligar em prod)

→ OK

### Policy 2: Servers → Internet (atualizações)

Name: Servers-to-Internet

Incoming Interface: Servers (VLAN40)

Outgoing Interface: port1

Source: Servers-Subnet

Destination: all

Service: ALL

Action: ACCEPT

NAT: ☑ Enable NAT

→ OK

### Policy 3: Estações → File Server (SMB)

Name: VLANs-to-FileServer

Incoming Interface: VLAN10, VLAN20, VLAN30

Outgoing Interface: Servers

Source: VLAN10-Subnet, VLAN20-Subnet, VLAN30-Subnet

Destination: File-Server (objeto com IP 192.168.1.10)

Service: SMB (porta 445), Microsoft-DS (445)

Action: ACCEPT

NAT: ❌ (não precisa de NAT entre VLANs)

→ OK

### Policy 4: Estações → AD/DNS (autenticação)

Name: VLANs-to-AD-DNS

Incoming Interface: VLAN10, VLAN20, VLAN30

Outgoing Interface: Servers

Source: VLAN10-Subnet, VLAN20-Subnet, VLAN30-Subnet

Destination: AD-Server (objeto com IP 192.168.1.10)

Service: DNS, Kerberos, LDAP, RPC

Action: ACCEPT

→ OK

⚠️ **Sem essas policies, as estações NÃO conseguem entrar no domínio nem acessar compartilhamento!**

## 2.8 Roteamento estático (se necessário)

Geralmente o FortiGate pega rota default via DHCP na WAN. Mas se for IP fixo:

Network → Static Routes → Create New

Destination: 0.0.0.0/0

Interface: port1 (WAN)

Gateway: 200.x.x.1 (gateway do modem)

→ OK

## 2.9 Testes de validação (importantíssimo pra prova!)

**Mostra que você sabe testar:**

1. **Ping do FortiGate pra internet:**

FortiGate CLI: execute ping 8.8.8.8

2. **Ping do FortiGate pra VLAN:**

FortiGate CLI: execute ping 192.168.10.1

3. **De uma estação na VLAN10, ping no gateway:**

cmd: ping 192.168.10.1

4. **De uma estação, ping no DC:**

cmd: ping 192.168.1.10

5. **De uma estação, ping em domínio externo:**

cmd: ping google.com

nslookup google.com  (deve retornar IP)

6. **De uma estação, acessar compartilhamento:**

Explorer: \\192.168.1.10\Compartilhado$

7. **De uma estação, ingressar no domínio:**

Configurações → System → About → Advanced → Rename PC → Domain

## 2.10 Troubleshooting comum

| **Sintoma** | **Causa provável** | **Solução** |
|---|---|---|
| Estação não pega IP | DHCP Relay não configurado | Configurar relay apontando pro DC |
| Estação pega IP mas não navega | Policy de saída não existe | Criar policy VLAN → WAN com NAT |
| Estação não acha o domínio | DNS errado / firewall bloqueando | Verificar DNS = 192.168.1.10, policy DNS aberta |
| Não consegue logar no domínio | Horário/hora diferente (mais de 5 min) | Sincronizar com `w32tm /resync` |
| SMB não funciona entre VLANs | Policy não tem porta 445 | Adicionar service SMB |
| Lentidão na navegação | MTU errado na VLAN | Setar MTU 1500 (padrão) na interface |

# PARTE 3: GPO ESSENCIAIS (pra mostrar conhecimento em entrevista)

**Tempo estimado: 15 minutos**

## 3.1 GPO de Segurança (Password Policy)

**Computer Config → Policies → Windows Settings → Security Settings → Account Policies → Password Policy:**

Enforce password history: 5

Maximum password age: 90 days

Minimum password age: 1 day

Minimum password length: 8

Password must meet complexity requirements: Enabled

Store passwords using reversible encryption: Disabled

**Account Lockout Policy:**

Account lockout threshold: 5 invalid logon attempts

Account lockout duration: 30 minutes

Reset account lockout counter after: 30 minutes

## 3.2 GPO de Logon Script

**User Config → Policies → Windows Settings → Scripts (Logon/Logoff) → Logon:**

Script Name: \\empresa.local\NETLOGON\logon.bat

**Criar o script:**

\\empresa.local\NETLOGON\

└── logon.bat

**Conteúdo exemplo:**

@echo off

net use H: \\SRV-DC01\Compartilhado$ /persistent:no

net use S: \\SRV-DC01\%username%$ /persistent:no

msg %username% "Bem-vindo, %username%! Hoje é %date%."

⚠️ A pasta `NETLOGON` é criada automaticamente quando você instala AD. É compartilhada como `\\<dominio>\NETLOGON`.

## 3.3 GPO de Pasta Redirecionada (Folder Redirection)

**User Config → Policies → Windows Settings → Folder Redirection:**

Documents:

Setting: Basic - Redirect everyone's folder to the same location

Target path: \\SRV-DC01\Users$\%username%\Documents

☐ Move the contents of Documents to the new location

**Vantagem:** usuário loga em qualquer máquina e tem os mesmos arquivos.

## 3.4 GPO de Firewall do Windows

**Computer Config → Policies → Windows Settings → Security Settings → Windows Defender Firewall:**

Windows Defender Firewall: Enable

Inbound connections: Block

Outbound connections: Allow

**Importante:** deixa o Windows Defender ativo e gerenciado centralmente.

## 3.5 GPO de Software Installation (MSI)

**Computer Config → Policies → Software Settings → Software Installation:**

New → Package

Caminho UNC: \\empresa.local\NETLOGON\Software\7zip.msi

Deployment method: Assigned

→ Open

**Aparece no Programs and Features da estação, instala automaticamente no próximo logon.**

## 3.6 Comando pra forçar atualização de GPO

gpupdate /force

gpresult /r          (mostra GPOs aplicadas no user)

gpresult /h report.html  (gera relatório HTML)

# PARTE 4: NAT NO FORTIGATE (Origem, Destino, Tipos)

**Tempo estimado: 15 minutos**

## 4.1 Conceito de NAT

**NAT = Network Address Translation**

- Traduz IP privado (RFC 1918: 10/8, 172.16/12, 192.168/16) em IP público (e vice-versa)
- Sem NAT, IPs privados NÃO navegam na internet (roteadores da internet descartam)
## 4.2 Tipos de NAT

### **Source NAT (SNAT)** — saída pra internet

- **Muitos-para-um (PAT/Port Address Translation)** ← o mais comum
  - 100 estações saem pelo MESMO IP público
  - Diferenciadas pela porta de origem
- **Um-para-um (Static NAT)**
  - 1 IP privado ↔ 1 IP público (pra servidores acessíveis da internet)
### **Destination NAT (DNAT)** — entrada da internet

- **Port Forwarding / Virtual IP**
  - Internet → IP público:porta → IP privado:porta
  - Ex: 200.x.x.10:443 → 192.168.1.10:443 (HTTPS do servidor)
### **Policy-based NAT**

- NAT acontece **dentro de uma firewall policy**
- É o que a gente usa em 90% dos casos
- Vantagem: tudo numa tela só, fica claro quem fala com quem
## 4.3 Como configurar NAT no FortiGate

### Source NAT (saída - o mais comum)

Policy & Objects → Firewall Policy → Create New

...

Action: ACCEPT

NAT: ☑ Enable NAT   ← ISSO AQUI

IP Pool: (vazio = usa IP da interface de saída)

→ OK

### Destination NAT (entrada - Port Forwarding)

Policy & Objects → Virtual IPs → Create New

Name: Server-HTTPS-In

Interface: port1 (WAN)

External IP: 200.x.x.10

Mapped IP: 192.168.1.10

Port Forwarding: ☑

Protocol: TCP

External Service Port: 443

Map to Port: 443

→ OK

Policy & Objects → Firewall Policy → Create New

Name: Internet-to-Server-HTTPS

Incoming: port1 (WAN)

Outgoing: Servers

Source: all

Destination: Server-HTTPS-In (o VIP que criamos)

Service: HTTPS

Action: ACCEPT

NAT: ❌ (não precisa — DNAT já tá no VIP)

→ OK

### IP Pool (saída por IP específico)

Policy & Objects → IP Pools → Create New

Name: Pool-Outbound

Type: One-to-One

External IP Range: 200.x.x.100 - 200.x.x.110

Internal IP Range: 192.168.10.100 - 192.168.10.110

→ OK

**Usar na policy:**

NAT: ☑ Enable NAT

IP Pool: Pool-Outbound (em vez de IP da interface)

## 4.4 Testando NAT

**Do PC de teste:**

# Ver IP público que o FortiGate te deu

curl ifconfig.me

# ou

nslookup myip.opendns.com resolver1.opendns.com

**No FortiGate:**

CLI: diagnose sniffer packet port1 'host 8.8.8.8' 4

(vê os pacotes saindo e voltando)

**No log do FortiGate:**

Log & Report → Forward Traffic

Filtra por Source: sua VLAN

Mostra: src IP, dst IP, porta, NAT aplicado

# PARTE 5: ROTEIRO DE EXECUÇÃO PRA PROVA (2 HORAS)

**Sequência otimizada pra gabaritar**

## ⏰ Timeline sugerida

| **Tempo** | **Atividade** | **Dica** |
|---|---|---|
| **0-10 min** | Ler o cenário, perguntar, planejar | NÃO comece a mexer sem entender |
| **10-30 min** | Windows Server: hostname + IP + promove DC + DNS | **Mais demorado, faça primeiro** |
| **30-45 min** | Instalar DHCP, criar scopes por VLAN | Lembre do relay no FortiGate |
| **45-60 min** | Criar OUs, usuários, grupos no AD | Organize bem as OUs |
| **60-75 min** | Criar GPO + File Server + compartilhar pasta | Testa o acesso |
| **75-90 min** | FortiGate: VLANs, sub-interfaces, trunk | Cuidado com a ordem |
| **90-110 min** | FortiGate: DHCP relay + policies | Policies erradas = 80% das falhas |
| **110-120 min** | Testar tudo, documentar, apresentar | Validação é TUDO |

## 💡 Dicas de ouro pra se destacar

1. **Fale em voz alta o que está fazendo** — "Vou criar a VLAN 10 porque a topologia diz..."
2. **Explique o POR QUÊ, não só o COMO** — avaliador quer ver raciocínio
3. **Se der erro, mostra como debugar** — `ping`, `tracert`, `nslookup`, log do FortiGate
4. **Documente a config** — anota as principais decisões (IP, ranges, policy)
5. **Valide ao final** — "Vou testar agora se a estação consegue entrar no domínio"
## 🚨 Erros clássicos que custam a vaga

- ❌ **Colocar IP de DHCP no DC** — DC tem que ter IP fixo
- ❌ **Esquecer de configurar o DNS na estação** — sem DNS, não acha o domínio
- ❌ **Não criar a policy de saída** — VLAN isolada, nada navega
- ❌ **Esquecer o NAT na policy** — IP privado não navega
- ❌ **Mudar senha do admin sem anotar** — "perdi" o acesso
- ❌ **Não testar no final** — 5 min de teste vale por 1h de configuração
- ❌ **Misturar ranges de IP** — VLAN 10 começa em .1 mas DHCP começa em .100 (gateway não pode estar no range)
## ❓ Perguntas que podem cair na entrevista (depois da prova)

1. "Por que você usou VLAN em vez de separar fisicamente?" → Custo, flexibilidade, gerenciamento centralizado
2. "Por que DHCP Relay e não DHCP Server em cada VLAN?" → Centralização, mais fácil gerenciar, menos pontos de falha
3. "Como você faria se precisasse de alta disponibilidade no AD?" → 2 DCs, replicação, FSMO roles distribuídas, virtualização
4. "O que acontece se o FortiGate cair?" → Depende do requisito. Backup de configuração, HA (2 FortiGates em cluster)
5. "Como você monitora isso em produção?" → FortiAnalyzer, Zabbix, PRTG, Grafana + Prometheus
6. "Qual a diferença entre NSE 1, 2 e 3?" → NSE 1-2: conhecimento geral, NSE 3:Associate (configuração), NSE 4-7: profissional, NSE 8: expert

# 📚 Fontes de estudo recomendadas

## Documentação oficial (sempre a primeira referência)

- **Microsoft Learn:** https://learn.microsoft.com (tudo de Windows Server, AD, GPO)
- **Fortinet Documentation:** https://docs.fortinet.com (FortiOS, FortiGate)
- **Cisco:** https://www.cisco.com/c/en/us/support/docs (VLAN, trunk, STP)
## Cursos online (pra praticar antes da prova)

- **Udemy:** curso de Windows Server + Fortigate (R$30-100)
- **CBT Nuggets / Pluralsight:** mais profundo (assinatura)
- **YouTube:** Professores brasileiros como "Bóson Treinamentos", "TekZoom", "Gabriel Pacheco"
## Labs práticos (de graça)

- **EVE-NG / GNS3:** simulam FortiGate e Windows Server
- **VirtualBox + Vagrant:** lab mais simples
- **VulnHub:** pra pentest (não pra infra, mas bom pra entender ataques)
## Certificações (ordem de prioridade pra carreira)

1. **Fortinet NSE 1-3** (grátis, online, rápido) ← comece por aqui
2. **Microsoft AZ-800/801** (Windows Server Hybrid) ← vale muito
3. **Cisco CCNA** (networking fundamental)
4. **CompTIA Security+** (base de segurança)
5. **Fortinet NSE 4** (configuração real do FortiGate)
6. **Microsoft MCSA/MCSE** (se for foco em Windows)

# 🎯 RESUMO PRA IMPRIMIR (cola mental)

[Topologia]

Internet ── WAN ── FortiGate ── Trunk (port2) ── Switch ── VLAN10, 20, 30, Servers

└─ Servers: DC + DHCP + DNS + File Server

[IPs que você vai usar]

WAN (DHCP):       200.x.x.x (do modem)

Servers:          192.168.1.0/24  (gateway: .1 = FortiGate, DC: .10)

VLAN10:           192.168.10.0/24 (gateway: .1)

VLAN20:           192.168.20.0/24 (gateway: .1)

VLAN30:           192.168.30.0/24 (gateway: .1)

[Portas/serviços críticos]

SMB:        445/TCP    (compartilhamento de arquivos)

LDAP:       389/TCP    (autenticação AD)

LDAPS:      636/TCP    (LDAP sobre TLS)

Kerberos:   88/TCP     (autenticação)

DNS:        53/TCP/UDP (resolução de nomes)

DHCP:       67/UDP server, 68/UDP client

RDP:        3389/TCP   (acesso remoto)

HTTP:       80/TCP

HTTPS:      443/TCP

[Comandos Windows importantes]

gpupdate /force              # força atualização de GPO

gpresult /r                  # mostra GPOs aplicadas

nslookup <domínio>           # testa DNS

ipconfig /all                # vê config de rede

ipconfig /release            # libera DHCP

ipconfig /renew              # pega novo DHCP

ping -t <IP>                 # ping contínuo

tracert <IP>                 # rota

net use                      # mapeamentos de rede

net user                     # lista usuários

w32tm /resync                # sincroniza hora

Add-Computer -DomainName ... # ingressa no domínio

[Comandos FortiGate CLI]

get system interface         # vê interfaces

get system dns               # vê DNS

get router info routing-table all  # vê rotas

execute ping <IP>            # testa conectividade

execute ping-options source <IP>  # força IP de origem

diagnose sniffer packet <iface> 'host <IP>' 4  # sniffa pacotes

diagnose debug reset         # desliga debug

show system interface port1  # vê config detalhada

get system status            # vê status geral

[Logs FortiGate]

Log & Report → Forward Traffic   # tráfego permitido

Log & Report → System Events     # eventos do sistema

Log & Report → Local Traffic     # tráfego interno (host do FortiGate)

[Política padrão do FortiGate]

Implicit Deny: tudo é BLOQUEADO por padrão

Você precisa criar policy EXPLICITA pra cada fluxo

**Boa prova, michê! Você tá pronto. (=^･ω･^=)** 🐾💛 Qualquer dúvida no dia, me chama que a gente resolve.

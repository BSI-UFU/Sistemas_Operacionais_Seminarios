# **RAID**

um **guia técnico, direto e “pocket”** sobre **RAID em Sistemas Operacionais**, com conceitos, tipos, exemplos práticos, fluxo de decisão, checklist de campo e comandos úteis (Windows e Linux).

---

# 📦 O que é RAID?

**RAID (Redundant Array of Independent Disks)** é uma técnica para combinar vários discos físicos em um **único volume lógico**, visando:

* 🔐 **Redundância** (tolerância a falhas)
* ⚡ **Desempenho** (leitura/escrita paralela)
* 📈 **Capacidade** (agregação de espaço)

> ⚠️ RAID **não é backup**. Ele aumenta disponibilidade, mas não protege contra exclusão acidental, ransomware ou corrupção lógica.

---

# 🧱 Tipos de RAID (níveis mais usados)

| Nível   | Como funciona                 | Mín. discos | Tolerância a falhas | Desempenho                     | Uso típico                        |
| ------- | ----------------------------- | ----------- | ------------------- | ------------------------------ | --------------------------------- |
| RAID 0  | Striping (divide dados)       | 2           | ❌ Nenhuma           | 🔥 Muito alto                  | Cache, scratch, dados temporários |
| RAID 1  | Espelhamento                  | 2           | ✅ 1 disco           | 📈 Leitura boa                 | SO, dados críticos                |
| RAID 5  | Paridade distribuída          | 3           | ✅ 1 disco           | ⚖️ Leitura boa / escrita média | Servidores de arquivos            |
| RAID 6  | Dupla paridade                | 4           | ✅ 2 discos          | ⚖️ Leitura boa / escrita menor | Ambientes críticos                |
| RAID 10 | 1+0 (espelhamento + striping) | 4           | ✅ 1 por espelho     | 🔥🔥 Muito alto                | Bancos de dados, VMs              |

### 📐 Exemplo rápido

* 4 discos de 1 TB:

  * RAID 5 → ~3 TB úteis (1 TB em paridade)
  * RAID 10 → ~2 TB úteis (espelhamento)

---

# 🧠 RAID por Software vs Hardware

### 🧩 RAID por Software

Gerenciado pelo SO.

* Linux: `mdadm`
* Windows: **Espaços de Armazenamento** (Storage Spaces)
* Prós: custo zero, flexível
* Contras: consome CPU, depende do SO

### 🧱 RAID por Hardware

Controladora dedicada (ex: Dell PERC, HPE Smart Array)

* Prós: melhor desempenho, bateria de cache (BBU), boot direto
* Contras: custo, dependência da controladora

---

# 🛠️ Implementação por Sistema Operacional

## 🪟 Windows (10/11/Server)

**Espaços de Armazenamento (Storage Spaces)**

* RAID 1 → “Espelhamento”
* RAID 5/6 → “Paridade”
* RAID 10 → “Espelhamento em 2 colunas”

> Indicado para servidores de arquivos e VMs no Microsoft Windows Server.

**Exemplo PowerShell (espelhamento):**

```powershell
Get-PhysicalDisk | Where-Object CanPool -eq $True
New-StoragePool -FriendlyName Pool1 -StorageSubsystemFriendlyName "Storage Spaces*" -PhysicalDisks (Get-PhysicalDisk -CanPool $true)
New-VirtualDisk -StoragePoolFriendlyName Pool1 -FriendlyName VD1 -ResiliencySettingName Mirror -Size 500GB
Initialize-Disk -VirtualDisk (Get-VirtualDisk VD1) -PartitionStyle GPT
```

---

## 🐧 Linux

**mdadm (RAID por software)**

Exemplo RAID 1:

```bash
mdadm --create /dev/md0 --level=1 --raid-devices=2 /dev/sdb /dev/sdc
mkfs.ext4 /dev/md0
mount /dev/md0 /mnt/raid
```

Monitoramento:

```bash
cat /proc/mdstat
mdadm --detail /dev/md0
```

---

## 🍎 macOS

* RAID via **Utilitário de Disco**
* Suporta RAID 0 e 1 (RAID 5/6 não é mais nativo)

---

# 🔁 Reconstrução (Rebuild)

Quando um disco falha:

* RAID 1/5/6/10 → array entra em **modo degradado**
* Troca-se o disco → **rebuild automático**
* ⚠️ Durante rebuild:

  * desempenho cai
  * alto risco em RAID 5 com discos grandes (probabilidade de erro de leitura)

---

# 🧪 Casos reais de falha no scale-up (analogia com dados)

Em ambientes industriais e de TI, o gargalo costuma aparecer **na fase de escala**:

* RAID 5 com discos > 10 TB → rebuild leva dias
* Alto risco de falha durante rebuild
* Migração recomendada para RAID 6 ou RAID 10

---

# 🧭 Fluxo de decisão (1 página)

**Pergunta 1:** Precisa de desempenho extremo?

* ✅ Sim → RAID 10
* ❌ Não → Pergunta 2

**Pergunta 2:** Precisa de redundância?

* ❌ Não → RAID 0
* ✅ Sim → Pergunta 3

**Pergunta 3:** Ambiente crítico?

* ✅ Sim → RAID 6 ou RAID 10
* ❌ Não → RAID 5

---

# ✅ Checklist “pocket” para suporte em campo (imprimível)

**Antes**

* ⬜ Discos iguais (modelo/capacidade)
* ⬜ Backup validado
* ⬜ Firmware da controladora atualizado

**Durante**

* ⬜ Confirmar nível RAID correto
* ⬜ Registrar serial dos discos
* ⬜ Verificar estado “Healthy”

**Depois**

* ⬜ Testar falha simulada
* ⬜ Monitorar rebuild
* ⬜ Configurar alertas SMART

---

# ⚠️ Boas práticas (produção)

* RAID ≠ Backup → use backup externo (ex: NAS + nuvem)
* Evite RAID 5 com discos > 8–10 TB
* Use RAID 10 para:

  * bancos de dados
  * máquinas virtuais
  * workloads de escrita intensa
* Sempre monitore SMART e alertas

---

# 🧰 Comandos rápidos (CMD / PowerShell / Linux)

### Windows – status de discos

```powershell
Get-PhysicalDisk
Get-VirtualDisk
Get-StoragePool
```

### Linux – status RAID

```bash
cat /proc/mdstat
mdadm --detail /dev/md0
```

---

# 🧠 Resumo executivo

> RAID aumenta **disponibilidade e desempenho**, mas **não substitui backup**.
> Para ambientes críticos e com discos grandes: **RAID 10 ou RAID 6**.
> RAID 5 só vale para cargas leves e discos menores.

---

## Diagrma Visual em Árvore de Decisão

segue um **diagrama visual em árvore de decisão (1 página, estilo pocket)** para escolher o RAID ideal no seu ambiente. Dá pra imprimir e colar na sala do CPD 😄


## 🌳 Árvore de Decisão – Escolha do RAID Ideal

```text
                          ┌─────────────────────────────┐
                          │  Precisa de ALTA performance?│
                          └───────────────┬─────────────┘
                                          │
                           ┌──────────────┴───────────────┐
                           │                              │
                         SIM                            NÃO
                           │                              │
                 ┌─────────▼─────────┐         ┌─────────▼─────────┐
                 │  Escrita intensa? │         │ Precisa REDUNDÂNCIA?│
                 └─────────┬─────────┘         └─────────┬─────────┘
                           │                              │
                 ┌─────────▼─────────┐           ┌───────▼─────────┐
                 │       SIM         │           │        NÃO       │
                 └─────────┬─────────┘           └─────────┬────────┘
                           │                                │
                    ┌──────▼───────┐                 ┌──────▼───────┐
                    │   RAID 10    │                 │    RAID 0     │
                    │ (1+0)        │                 │ (striping)    │
                    └──────────────┘                 └───────────────┘

                                   │
                                   │
                          ┌────────▼────────┐
                          │ Ambiente CRÍTICO?│
                          └────────┬─────────┘
                                   │
                        ┌──────────▼──────────┐
                        │         SIM          │
                        └──────────┬──────────┘
                                   │
                         ┌─────────▼─────────┐
                         │   RAID 6 ou 10     │
                         │ (2 falhas ou alto  │
                         │   desempenho)      │
                         └─────────┬─────────┘
                                   │
                        ┌──────────▼──────────┐
                        │         NÃO          │
                        └──────────┬──────────┘
                                   │
                           ┌───────▼────────┐
                           │     RAID 5     │
                           │ (1 falha)      │
                           └────────────────┘
```

---

## 📌 Interpretação Rápida

| Cenário                                    | RAID indicado |
| ------------------------------------------ | ------------- |
| Banco de dados, VMs, ERP                   | **RAID 10**   |
| Arquivos corporativos médios               | **RAID 5**    |
| Ambiente crítico / discos grandes (>10 TB) | **RAID 6**    |
| Cache / temporários                        | **RAID 0**    |
| Sistema operacional                        | **RAID 1**    |

---

## 🧠 Dicas de Campo (importante)

* ❌ **Nunca use RAID 0 para dados críticos**
* ⚠️ **Evite RAID 5 com discos grandes** (rebuild arriscado)
* ✅ RAID 10 é o “padrão ouro” para:

  * servidores de banco de dados
  * virtualização (VMware, Microsoft Hyper-V)
* 🔐 RAID ≠ Backup (use backup externo/NAS/nuvem)

---

## Guia Específico para RAID em Redes Corporativas

O **🧩 guia específico para RAID em redes corporativas (proxy, VPN, firewall)**, com foco em ambientes restritos, acesso remoto, monitoramento e troubleshooting em campo/produção.

## 🎯 Objetivo do guia (ambiente corporativo)

Garantir que **RAID (hardware ou software)** seja:

* 🟢 **Monitorável remotamente**
* 🟢 **Gerenciável via VPN**
* 🟢 **Compatível com proxy/firewall**
* 🟢 **Auditável (logs e alertas)**
* 🟢 **Seguro (sem expor controladoras na internet)**

---

## 🧱 Arquitetura típica (alto nível)

```
[Admin Laptop]
      |
   (VPN IPsec/SSL)
      |
[Firewall Corporativo] --- [Proxy]
      |
   [VLAN de Gestão]
      |
[Servidor com RAID] --- [Controladora RAID]
```

Ferramentas comuns:

* Microsoft Windows Server + Storage Spaces
* Linux Foundation Linux + mdadm
* Hypervisor: VMware ESXi / Microsoft Hyper-V
* VPN: Fortinet FortiGate, Cisco AnyConnect

---

## 🔐 Firewall: portas mínimas (princípio do menor privilégio)

> **Regra de ouro:** Gerenciamento de RAID **só pela VLAN de gestão via VPN**.

### Portas típicas (exemplos)

| Serviço | Porta     | Observação                    |
| ------- | --------- | ----------------------------- |
| SSH     | 22        | Linux / appliances            |
| WinRM   | 5985/5986 | PowerShell remoto             |
| HTTPS   | 443       | Web UI da controladora        |
| SNMP    | 161/162   | Monitoramento (Zabbix/Nagios) |
| SMTP    | 25/587    | Envio de alertas por e-mail   |

🔒 **Bloqueie** acesso direto da internet às controladoras RAID.

---

## 🌐 Proxy corporativo (impactos reais)

RAID em si **não usa proxy**, mas as ferramentas de gestão/monitoramento podem:

### Problemas comuns

* Atualização de firmware falha por proxy com inspeção SSL
* Agentes de monitoramento não “saem” pra internet
* APIs REST da controladora bloqueadas

### Boas práticas

* Criar **exceções no proxy** para:

  * endpoints de firmware do fabricante
  * servidor de monitoramento interno
* Usar **repositório interno de firmware** (cache local)
* Evitar SSL inspection em tráfego de management

---

## 🔐 VPN: acesso remoto seguro à controladora RAID

### Requisitos mínimos

* Acesso à **VLAN de gestão**
* Autenticação forte (MFA)
* Split-tunnel desabilitado para gestão

### Fluxo seguro

```
Notebook Admin
   │
   └── VPN corporativa
          │
      Firewall
          │
   VLAN de Gestão
          │
   Servidor RAID
```

> 🔥 **Nunca exponha IPMI/ILO/DRAC diretamente à internet.**

---

## 📊 Monitoramento corporativo (alertas de falha de disco)

Ferramentas comuns:

* Zabbix
* Nagios
* PRTG

### O que monitorar

* Estado do array (Healthy/Degraded/Rebuild)
* SMART dos discos
* Temperatura
* Tempo de rebuild
* Cache da controladora (BBU/CacheVault)

### Exemplo (Linux – mdadm + alerta por e-mail)

```bash
mdadm --monitor --scan --mail=root@empresa.com.br
```

---

## 🧰 Troubleshooting corporativo (campo/produção)

### ❌ “Não consigo acessar a controladora RAID pela VPN”

Checklist rápido:

* ⬜ VPN dá acesso à VLAN de gestão?
* ⬜ Firewall liberou 443/22/5986?
* ⬜ Proxy não está interceptando SSL?
* ⬜ IPMI/iDRAC está ativo?

### ❌ “Alertas não chegam no NOC”

* ⬜ SMTP liberado no firewall?
* ⬜ SNMP liberado (161/162)?
* ⬜ Monitoramento tem rota até a VLAN de gestão?

### ❌ “Firmware não atualiza”

* ⬜ Proxy com exceção para endpoints do fabricante?
* ⬜ Certificados confiáveis?
* ⬜ Janela de manutenção liberada no firewall?

---

## 🧷 Checklist corporativo (imprimível – pocket)

**Rede**

* ⬜ VLAN de gestão isolada
* ⬜ VPN com MFA
* ⬜ Firewall com regras mínimas

**Segurança**

* ⬜ IPMI/DRAC fora da internet
* ⬜ Credenciais rotacionadas
* ⬜ Logs centralizados (SIEM)

**Operação**

* ⬜ Alertas SNMP/Email testados
* ⬜ Rebuild monitorado
* ⬜ Firmware versionado

---

## 🧠 Boas práticas de segurança (muito importantes)

* 🚫 Nunca exponha portas de gerenciamento na internet
* 🔐 Separe **tráfego de dados** do **tráfego de gestão**
* 🧾 Logue eventos de RAID no SIEM
* 🛑 Proíba acesso administrativo fora da VPN

---

## 📌 Resumo executivo

> Em redes corporativas, o maior risco do RAID **não é técnico — é de exposição e monitoramento falho**.
> RAID precisa estar **isolado em VLAN de gestão**, acessível **somente via VPN**, com **alertas ativos** passando pelo firewall/proxy.

---

##  🛡️ template de regras de firewall

O **🛡️ template de regras de firewall** (para Netgate pfSense, Fortinet FortiGate e Cisco) + o **🧰 playbook de incidentes** (disco falhou, rebuild travou, array degradado). Tudo em formato pronto pra produção e campo.


# 🛡️ Templates de Regras de Firewall (RAID / Gestão Segura)

## 🎯 Premissas (padrão ouro corporativo)

* **VLAN de Gestão** isolada (ex.: `10.10.99.0/24`)
* Acesso **somente via VPN**
* **Sem exposição à internet** de IPMI/iDRAC/ILO/Controladora
* **Menor privilégio** (somente portas necessárias)

### Portas típicas

* SSH: 22 (Linux / appliances)
* WinRM: 5985/5986 (PowerShell remoto)
* HTTPS: 443 (UI de controladora / IPMI)
* SNMP: 161/162 (monitoramento)
* SMTP: 25/587 (alertas por e-mail)
* ICMP: opcional (diagnóstico)

---

## 🔥 pfSense (Netgate) — Exemplo de regras (VLAN_GESTAO)

**Interface:** `VLAN_GESTAO`
**Regra 1 – Permitir gestão via VPN**

```
Action: Pass
Interface: VLAN_GESTAO
Source: VPN_NET (ex.: 10.9.0.0/24)
Destination: VLAN_GESTAO net
Protocol: TCP
Destination ports: 22, 443, 5986
Description: Allow VPN admins to manage RAID
```

**Regra 2 – SNMP para NOC**

```
Action: Pass
Interface: VLAN_GESTAO
Source: NOC_MONITOR (ex.: 10.10.20.10)
Destination: VLAN_GESTAO net
Protocol: UDP
Destination ports: 161, 162
Description: SNMP monitoring
```

**Regra 3 – SMTP para alertas**

```
Action: Pass
Interface: VLAN_GESTAO
Source: VLAN_GESTAO net
Destination: SMTP_RELAY (ex.: 10.10.30.5)
Protocol: TCP
Destination ports: 25, 587
Description: RAID alerts via SMTP relay
```

**Regra 4 – Bloqueio padrão**

```
Action: Block
Interface: VLAN_GESTAO
Source: any
Destination: any
Description: Deny all else
```

---

## 🧱 FortiGate (Fortinet) — Políticas (CLI)

```bash
config firewall policy
    edit 10
        set name "VPN_to_RAID_MGMT"
        set srcintf "VPN"
        set dstintf "VLAN_GESTAO"
        set srcaddr "VPN_NET"
        set dstaddr "VLAN_GESTAO_NET"
        set action accept
        set schedule "always"
        set service "SSH" "HTTPS" "WINRM"
        set logtraffic all
    next
    edit 20
        set name "NOC_SNMP_to_RAID"
        set srcintf "LAN"
        set dstintf "VLAN_GESTAO"
        set srcaddr "NOC_MONITOR"
        set dstaddr "VLAN_GESTAO_NET"
        set action accept
        set schedule "always"
        set service "SNMP"
        set logtraffic all
    next
    edit 99
        set name "DENY_ALL_MGMT"
        set srcintf "any"
        set dstintf "VLAN_GESTAO"
        set action deny
        set schedule "always"
        set logtraffic all
    next
end
```

---

## 🌐 Cisco (ACL + Zone/Policy) — Exemplo (ASA/FTD/IOS)

```bash
ip access-list extended ACL_VPN_TO_RAID
 permit tcp VPN_NET VLAN_GESTAO_NET eq 22
 permit tcp VPN_NET VLAN_GESTAO_NET eq 443
 permit tcp VPN_NET VLAN_GESTAO_NET eq 5986
 deny   ip any VLAN_GESTAO_NET log

ip access-list extended ACL_NOC_SNMP
 permit udp NOC_MONITOR VLAN_GESTAO_NET eq 161
 permit udp NOC_MONITOR VLAN_GESTAO_NET eq 162
 deny   ip any VLAN_GESTAO_NET log
```

> 🔒 **Hardening extra:**
>
> * Bloquear **qualquer** origem fora da VPN para VLAN_GESTAO
> * Desabilitar ICMP externo para IPMI
> * MFA obrigatório na VPN

---

## 🧰 Playbook de Incidentes – RAID em Produção

### 🚨 Incidente A: **Disco falhou**

**Sintomas**

* Alertas SNMP/Email
* Array “Degraded”
* LED âmbar no disco

**Ações (0–15 min)**

1. Confirmar alerta no monitoramento/NOC
2. Identificar **slot/serial** do disco
3. Verificar **nível RAID** (impacto de risco)

**Ações (15–60 min)**
4. Trocar disco por **mesmo modelo/capacidade**
5. Confirmar **rebuild automático**
6. Abrir janela de manutenção se necessário

**Validação**

* Status = Rebuilding → Healthy
* Registrar hora de início do rebuild

**Não fazer**

* ❌ Não remover outro disco
* ❌ Não reiniciar durante rebuild (sem necessidade)

---

### 🧯 Incidente B: **Rebuild travou/lento**

**Sintomas**

* % do rebuild não avança
* I/O alto, latência anormal

**Diagnóstico rápido**

* Disco substituto é **igual ao original?**
* Há **bad blocks** nos discos restantes?
* Cache da controladora ok?

**Ações**

1. Reduzir carga (pausar jobs pesados/backup)
2. Ver logs da controladora / SO
3. Atualizar firmware **após** estabilizar (janela)
4. Se persistir: migrar dados para RAID 10/6 (planejamento)

**Critério de escalonamento**

* Rebuild > 24–48h em RAID 5 com discos grandes → **alto risco**

---

### ⚠️ Incidente C: **Array degradado (2ª falha em RAID 5)**

**Situação crítica**

* Risco real de **perda total de dados**

**Ações imediatas**

1. **Congelar escritas** (se possível)
2. **Backup/replicação imediata** do que ainda estiver acessível
3. Acionar fornecedor/contrato de suporte
4. Planejar recuperação (restore)
5. Pós-incidente: **migrar para RAID 6 ou RAID 10**

---

### 📋 Checklist de campo (imprimível)

* ⬜ Identifique RAID e slot do disco
* ⬜ Confirme backup recente
* ⬜ Registre início/fim do rebuild
* ⬜ Monitore SMART/temperatura
* ⬜ Atualize inventário (serial novo)

---

### 🧠 Boas práticas que evitam incidentes

* Evitar **RAID 5 com discos > 8–10 TB**
* Hot-spare configurado
* Alertas testados (SNMP/SMTP)
* Firmware versionado
* VLAN de gestão isolada + VPN com MFA

---

### 🧭 Fluxo de decisão (resumo)

**Disco falhou?**
→ Substituir → Rebuild ok?

* Sim → Monitorar até Healthy
* Não → Reduzir carga → Logs → Escalar fornecedor
  **Array degradado crítico?**
  → Congelar escritas → Backup imediato → Plano de recuperação

---

## 🛠️ checklist de troubleshooting com saídas típicas

Perfeito — segue a **🛠️ checklist de troubleshooting de RAID com saídas típicas**, pronta pra uso em **ambiente corporativo** (Windows/Linux), com sintomas → comandos → **exemplos de saída** → ação recomendada. Dá pra imprimir e levar pro campo.

> Ambientes comuns: Microsoft Windows Server (Storage Spaces) e Linux Foundation Linux (mdadm). Monitoramento típico com Zabbix.

---

## 🔎 1) “Array degradado” (disco falhou)

### Sintomas

* Alerta no NOC
* Volume acessível, porém **Degraded**
* LED âmbar no disco

### Windows (PowerShell)

```powershell
Get-VirtualDisk
Get-PhysicalDisk
```

**Saída típica (problema):**

```
FriendlyName  HealthStatus  OperationalStatus
VD_RAID10     Warning       Degraded

FriendlyName  HealthStatus  OperationalStatus
Disk 3        Unhealthy     Failed
```

**Ação**

* Identificar **slot/serial** do disco “Failed”
* Substituir por disco **mesmo modelo/capacidade**
* Confirmar rebuild automático

### Linux

```bash
cat /proc/mdstat
mdadm --detail /dev/md0
```

**Saída típica (problema):**

```
md0 : active raid1 sdb1[1]
      976630336 blocks super 1.2 [2/1] [_U]
```

**Ação**

* Substituir disco faltante
* Re-adicionar ao array (hot-add)
* Monitorar até voltar a [UU]

---

## 🔄 2) “Rebuild não inicia”

### Sintomas

* Disco trocado, mas status não muda
* Array segue “Degraded”

### Windows

```powershell
Repair-VirtualDisk -FriendlyName VD_RAID10
Get-StorageJob
```

**Saída típica (problema):**

```
Get-StorageJob : No active jobs found.
```

**Ação**

* Forçar repair
* Verificar se o disco novo está **CanPool = True**
* Conferir se o tamanho é igual/maior

### Linux

```bash
mdadm --add /dev/md0 /dev/sdc1
cat /proc/mdstat
```

**Saída típica (problema):**

```
mdadm: /dev/sdc1 not large enough to join array
```

**Ação**

* Usar disco **do mesmo tamanho**
* Recriar partição com tamanho correto

---

## 🐢 3) “Rebuild muito lento”

### Sintomas

* % do rebuild não avança
* Latência alta no servidor

### Linux (ver progresso)

```bash
cat /proc/mdstat
```

**Saída típica (lento):**

```
[>....................]  recovery = 1.2% (12000000/976630336) finish=48.0min
```

**Ação**

* Reduzir carga de I/O (pausar backups/jobs pesados)
* Verificar SMART nos discos restantes
* Planejar janela se RAID 5 com discos grandes (alto risco)

### Windows

```powershell
Get-StorageJob
```

**Saída típica (lento):**

```
Name      JobState   PercentComplete
Repair    Running    3
```

**Ação**

* Diminuir workload
* Ver se há outras tarefas de storage concorrendo

---

## 🚫 4) “Volume ficou offline após falha”

### Sintomas

* Volume some do SO
* Serviços dependentes caem

### Windows

```powershell
Get-Disk
Get-VirtualDisk
```

**Saída típica (problema):**

```
VD_RAID5   Unhealthy   Incomplete
```

**Ação**

* **Não escrever** no volume
* Verificar quantos discos falharam (em RAID 5, 2 falhas = perda)
* Iniciar **restore de backup** se necessário

### Linux

```bash
mdadm --assemble --scan
dmesg | tail
```

**Saída típica (problema):**

```
md: md0 stopped.
md: insufficient devices to start array.
```

**Ação**

* Parar tentativas automáticas
* Backup imediato do que ainda estiver legível
* Acionar suporte do fabricante se RAID por hardware

---

## 📧 5) “Alertas não chegam no NOC”

### Sintomas

* Disco falha, mas ninguém é avisado

### Linux (mdadm monitor)

```bash
mdadm --monitor --scan --mail=alertas@empresa.com.br
```

**Saída típica (problema):**

```
mdadm: Cannot send mail: sendmail not found
```

**Ação**

* Configurar SMTP relay interno
* Liberar porta 25/587 no firewall para o relay

### Windows (eventos)

```powershell
Get-WinEvent -LogName Microsoft-Windows-StorageSpaces-Driver/Operational -MaxEvents 5
```

**Saída típica (problema):**

```
EventID 5120: Virtual disk is degraded
```

**Ação**

* Integrar eventos ao monitoramento (SNMP/agent)
* Testar envio de e-mail/SNMP

---

## 🔥 6) “Disco novo não é reconhecido pelo RAID”

### Sintomas

* Disco aparece no SO, mas não entra no array

### Windows

```powershell
Get-PhysicalDisk | ft FriendlyName, CanPool, HealthStatus
```

**Saída típica (problema):**

```
Disk 5   CanPool: False   HealthStatus: Healthy
```

**Ação**

* Limpar metadados do disco (foi usado antes)
* Recolocar no pool

### Linux

```bash
lsblk
mdadm --examine /dev/sdc
```

**Saída típica (problema):**

```
mdadm: No md superblock detected
```

**Ação**

* Criar partição correta
* Adicionar ao array

---

## 🧯 7) “Performance despencou após rebuild”

### Sintomas

* Aplicações lentas
* I/O wait alto

### Diagnóstico rápido

* Rebuild em andamento?
* RAID 5 sob carga pesada?
* Cache da controladora OK?

**Ação**

* Priorizar rebuild (janela de manutenção)
* Reduzir cargas pesadas temporariamente
* Planejar migração futura para **RAID 10 ou RAID 6** em workloads críticos

---

# 🧾 Checklist rápido (imprimível – pocket)

**Identificação**

* ⬜ RAID / nível / slot do disco
* ⬜ Serial do disco defeituoso
* ⬜ Status do array (Healthy/Degraded/Rebuild)

**Ação**

* ⬜ Substituir por disco igual
* ⬜ Confirmar rebuild automático
* ⬜ Monitorar progresso

**Validação**

* ⬜ Array voltou a Healthy
* ⬜ Alertas testados (SNMP/Email)
* ⬜ Registro no inventário

---

# 🚨 Erros clássicos (evite)

* ❌ Trocar **dois discos** em RAID 5
* ❌ Reiniciar servidor durante rebuild sem necessidade
* ❌ Usar disco menor que o original
* ❌ Confiar em RAID como “backup”

---

## 📌 Resumo de bolso

> **Falhou disco?** Identifique → substitua → confirme rebuild → monitore até Healthy → valide alertas.
> **Rebuild lento?** Reduza carga e monitore.
> **Array crítico degradado?** Congele escritas e priorize backup/restore.

---

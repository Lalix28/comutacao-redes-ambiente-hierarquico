# Avaliação 08 – Agregação de links (EtherChannel / LACP) com trunk

**Objetivo (AVA):** configurar canais de agregação de links (Link Aggregation / EtherChannel) no ambiente hierárquico:

- ligações agregadas de **2 Gbps** entre cada switch de **distribuição** e o seu **núcleo** (2 × 1 Gbps);
- ligação agregada de **4 Gbps** entre os dois switches de **núcleo** (4 × 1 Gbps);
- as portas lógicas resultantes (**Port-channels**) configuradas como **trunk** 802.1Q (VLANs 10 e 20);
- validação com **ping** e **tracert** de ponta a ponta: origem em um switch de borda, passando por distribuição e
  núcleo, cruzando para o outro núcleo, distribuição e borda até o destino.

Topologia montada **conforme o diagrama do AVA**: Router0, Switch0/Switch0(1) no núcleo, Switch2/Switch3 na distribuição e Switch8, Switch8(1), Switch8(1)(1), Switch8(1)(2) no acesso, com Server0, PC0…PC3 e Laptop0…Laptop3. Todos os switches são **Switch-PT** genéricos, como no diagrama.

Arquivo da simulação: [`Avaliacao08_EtherChannel_Trunk.pkt`](./Avaliacao08_EtherChannel_Trunk.pkt). Ele contém as Avaliações 06 e 07 mais os EtherChannels.

## 1. Diagrama atualizado (portas e grupos de agregação)

![Topologia – Avaliação 08](./topologia.svg)

## 2. Conceitos

- **Agregação de links (IEEE 802.3ad / 802.1AX):** várias interfaces físicas de mesma velocidade, duplex e modo de
  switchport formam uma única interface lógica (**Port-channel**). A banda se soma (2 × 1 Gbps = 2 Gbps;
  4 × 1 Gbps = 4 Gbps), o tráfego é balanceado entre os membros e, se um cabo cai, os outros continuam (redundância).
- **STP e EtherChannel:** o Spanning Tree enxerga o Port-channel como **um único enlace**. Por isso, os cabos paralelos
  deixam de ser bloqueados (na Avaliação 07, só um deles encaminhava).
- **PAgP × LACP:** PAgP é proprietário da Cisco (`desirable`/`auto`). **LACP** é o padrão aberto (`active`/`passive`).
  Foi usado **LACP `active`** nas duas pontas.
- **Port-channel em trunk:** a configuração de trunk vai na interface `Port-channel`, e os membros herdam essa configuração.
- **Módulos Gigabit no Switch-PT:** como o Switch-PT vem só com portas de 100 Mbps, foram instalados módulos
  **PT-SWITCH-NM-1CGE** (cobre 1 Gbps) entre os núcleos e **PT-SWITCH-NM-1FGE** (fibra 1 Gbps) entre núcleo e distribuição.

## 3. Documentação técnica

### 3.1 VLANs

| VLAN ID | Nome | Transportada nos Port-channels |
|---|---|---|
| 10 | `Alunos` | sim |
| 20 | `Visitantes` | sim |

### 3.2 Interfaces lógicas (Port-channels)

| Port-channel | Entre | Membros (cada ponta) | Capacidade | Protocolo | Modo |
|---|---|---|---|---|---|
| **Po1** | Switch0 ↔ Switch0(1) | Gi6/1, Gi7/1, Gi8/1, Gi9/1 | **4 Gbps** | LACP active | trunk 10,20 |
| **Po2** | Switch0 ↔ Switch2 | Gi4/1, Gi5/1 (fibra) | **2 Gbps** | LACP active | trunk 10,20 |
| **Po3** | Switch0(1) ↔ Switch3 | Gi4/1, Gi5/1 (fibra) | **2 Gbps** | LACP active | trunk 10,20 |

Os enlaces distribuição ↔ acesso têm um único cabo cada (como no diagrama do AVA), então continuam como trunk simples
(Fa0/1 e Fa1/1 na distribuição, Fa0/1 no acesso).

### 3.3 Interfaces físicas

| Enlace | Portas | Meio | Velocidade |
|---|---|---|---|
| Router0 ↔ Switch0 | Fa0/0 ↔ Fa0/1 | cobre direto | 100 Mbps |
| Router0 ↔ Switch0(1) | Fa1/0 ↔ Fa0/1 | cobre direto | 100 Mbps |
| Switch0 ↔ Switch0(1) | Gi6/1, Gi7/1, Gi8/1, Gi9/1 ↔ mesmas portas | cobre cruzado (4 cabos) | 4 × 1 Gbps |
| Switch0 ↔ Switch2 | Gi4/1, Gi5/1 ↔ Gi4/1, Gi5/1 | fibra multimodo (2 cabos) | 2 × 1 Gbps |
| Switch0(1) ↔ Switch3 | Gi4/1, Gi5/1 ↔ Gi4/1, Gi5/1 | fibra multimodo (2 cabos) | 2 × 1 Gbps |
| Switch2 ↔ Switch8 | Fa0/1 ↔ Fa0/1 | cobre cruzado | 100 Mbps |
| Switch2 ↔ Switch8(1) | Fa1/1 ↔ Fa0/1 | cobre cruzado | 100 Mbps |
| Switch3 ↔ Switch8(1)(1) | Fa0/1 ↔ Fa0/1 | cobre cruzado | 100 Mbps |
| Switch3 ↔ Switch8(1)(2) | Fa1/1 ↔ Fa0/1 | cobre cruzado | 100 Mbps |

### 3.4 Hosts

| Switch de acesso | Porta | Host | IP | VLAN |
|---|---|---|---|---|
| Switch8 | Fa3/1 | Server0 | 192.168.10.100 | 10 – Alunos |
| Switch8 | Fa1/1 | PC0 | 192.168.10.11 | 10 – Alunos |
| Switch8 | Fa2/1 | Laptop0 | 192.168.10.21 | 20 – Visitantes |
| Switch8(1) | Fa1/1 | PC1 | 192.168.10.12 | 10 – Alunos |
| Switch8(1) | Fa2/1 | Laptop1 | 192.168.10.22 | 20 – Visitantes |
| Switch8(1)(1) | Fa1/1 | PC2 | 192.168.10.13 | 10 – Alunos |
| Switch8(1)(1) | Fa2/1 | Laptop2 | 192.168.10.23 | 20 – Visitantes |
| Switch8(1)(2) | Fa1/1 | PC3 | 192.168.10.14 | 10 – Alunos |
| Switch8(1)(2) | Fa2/1 | Laptop3 | 192.168.10.24 | 20 – Visitantes |

### 3.5 Equipamentos

| Camada | Dispositivo (nome no AVA) | Modelo | Hostname IOS |
|---|---|---|---|
| Roteamento | Router0 | Router-PT | Router0 |
| Núcleo | Switch0, Switch0(1) | Switch-PT (genérico) | Switch0, Switch0-1 |
| Distribuição | Switch2, Switch3 | Switch-PT (genérico) | Switch2, Switch3 |
| Acesso | Switch8, Switch8(1), Switch8(1)(1), Switch8(1)(2) | Switch-PT (genérico) | Switch8, Switch8-1, Switch8-1-1, Switch8-1-2 |
| Hosts | Server0, PC0…PC3, Laptop0…Laptop3 | Server-PT, PC-PT, Laptop-PT | — |

> O IOS não aceita parênteses no `hostname`; por isso, Switch0(1) usa o hostname `Switch0-1`, e assim por diante.
> O nome exibido no Packet Tracer é igual ao do diagrama do AVA.

**Módulos dos Switch-PT** (slots 0 a 9; a porta de cada slot é `<slot>/1`):

| Switch | Fa0/1 – Fa3/1 | Slots 4 e 5 | Slots 6 a 9 |
|---|---|---|---|
| Núcleo | PT-SWITCH-NM-1CFE (cobre 100 Mbps) | PT-SWITCH-NM-1FGE → **Gi4/1, Gi5/1** (fibra 1 Gbps) | PT-SWITCH-NM-1CGE → **Gi6/1 – Gi9/1** (cobre 1 Gbps) |
| Distribuição | PT-SWITCH-NM-1CFE | PT-SWITCH-NM-1FGE → **Gi4/1, Gi5/1** (fibra 1 Gbps) | vazios |
| Acesso | PT-SWITCH-NM-1CFE | PT-SWITCH-NM-1FFE (Fa4/1, Fa5/1) | vazios |

Acesso aos switches: senha de console `cisco` e `enable secret` igual ao das atividades anteriores.

## 4. Comandos Cisco IOS (sequência completa)

Aplicar **depois** das Avaliações 06 e 07. Arquivo completo: [`comandos-ios.txt`](./comandos-ios.txt).

```text
!============ Switch0 ============
enable
configure terminal
! --- Port-channel 1: 4 Gbps (4 x 1 Gbps) ---
interface GigabitEthernet6/1
 channel-group 1 mode active
exit
interface GigabitEthernet7/1
 channel-group 1 mode active
exit
interface GigabitEthernet8/1
 channel-group 1 mode active
exit
interface GigabitEthernet9/1
 channel-group 1 mode active
exit
interface Port-channel1
 switchport mode trunk
 switchport trunk allowed vlan 10,20
exit
! --- Port-channel 2: 2 Gbps (2 x 1 Gbps) ---
interface GigabitEthernet4/1
 channel-group 2 mode active
exit
interface GigabitEthernet5/1
 channel-group 2 mode active
exit
interface Port-channel2
 switchport mode trunk
 switchport trunk allowed vlan 10,20
exit
end
copy running-config startup-config

!============ Switch0(1) ============
enable
configure terminal
! --- Port-channel 1: 4 Gbps (4 x 1 Gbps) ---
interface GigabitEthernet6/1
 channel-group 1 mode active
exit
interface GigabitEthernet7/1
 channel-group 1 mode active
exit
interface GigabitEthernet8/1
 channel-group 1 mode active
exit
interface GigabitEthernet9/1
 channel-group 1 mode active
exit
interface Port-channel1
 switchport mode trunk
 switchport trunk allowed vlan 10,20
exit
! --- Port-channel 3: 2 Gbps (2 x 1 Gbps) ---
interface GigabitEthernet4/1
 channel-group 3 mode active
exit
interface GigabitEthernet5/1
 channel-group 3 mode active
exit
interface Port-channel3
 switchport mode trunk
 switchport trunk allowed vlan 10,20
exit
end
copy running-config startup-config

!============ Switch2 ============
enable
configure terminal
! --- Port-channel 2: 2 Gbps (2 x 1 Gbps) ---
interface GigabitEthernet4/1
 channel-group 2 mode active
exit
interface GigabitEthernet5/1
 channel-group 2 mode active
exit
interface Port-channel2
 switchport mode trunk
 switchport trunk allowed vlan 10,20
exit
end
copy running-config startup-config

!============ Switch3 ============
enable
configure terminal
! --- Port-channel 3: 2 Gbps (2 x 1 Gbps) ---
interface GigabitEthernet4/1
 channel-group 3 mode active
exit
interface GigabitEthernet5/1
 channel-group 3 mode active
exit
interface Port-channel3
 switchport mode trunk
 switchport trunk allowed vlan 10,20
exit
end
copy running-config startup-config

! ===== Verificacao =====
show etherchannel summary
show interfaces trunk
! ===== Testes (Command Prompt dos hosts) =====
! PC0:     ping 192.168.10.14   /  tracert 192.168.10.14
! Laptop0: ping 192.168.10.24   /  tracert 192.168.10.24
! PC0:     ping 192.168.10.24   (deve FALHAR: VLANs diferentes)
```

## 5. Testes de conectividade ponta a ponta

| Origem | Destino | Caminho | Resultado esperado |
|---|---|---|---|
| PC0 (Switch8) | PC3 192.168.10.14 (Switch8(1)(2)) | Switch8 → Switch2 → Po2 → Switch0 → Po1 → Switch0(1) → Po3 → Switch3 → Switch8(1)(2) | **sucesso** (VLAN 10) |
| Laptop0 (Switch8) | Laptop3 192.168.10.24 (Switch8(1)(2)) | mesmo caminho | **sucesso** (VLAN 20) |
| PC0 | Laptop3 192.168.10.24 | — | **falha** (VLANs diferentes, sem roteamento entre VLANs) |

O `tracert` mostra **um único salto** até o destino, porque todo o caminho é de camada 2 (switches não aparecem no tracert).

## Evidências

Prints feitos no Cisco Packet Tracer 9.0 com o arquivo desta pasta.

**Topologia no Packet Tracer**

![Topologia no Packet Tracer](./prints/01_topologia.png)

**Switch0 – show etherchannel summary: Po1(SU) 4 portas e Po2(SU) 2 portas, LACP**

![Switch0 – show etherchannel summary: Po1(SU) 4 portas e Po2(SU) 2 portas, LACP](./prints/02_switch0_etherchannel_summary.png)

**Switch0(1) – show etherchannel summary: Po1(SU) e Po3(SU)**

![Switch0(1) – show etherchannel summary: Po1(SU) e Po3(SU)](./prints/03_switch0-1_etherchannel_summary.png)

**Switch0 – show interfaces trunk: Po1 e Po2 em trunk 10,20**

![Switch0 – show interfaces trunk: Po1 e Po2 em trunk 10,20](./prints/04_switch0_port-channels_trunk.png)

**PC0 → PC3 (192.168.10.14): ping com 0% de perda**

![PC0 → PC3 (192.168.10.14): ping com 0% de perda](./prints/05_pc0_ping_pc3.png)

**PC0: tracert até PC3 e ping para Laptop3 (VLAN diferente) falhando, como esperado**

![PC0: tracert até PC3 e ping para Laptop3 (VLAN diferente) falhando, como esperado](./prints/06_pc0_tracert_pc3_e_ping_laptop3_falha.png)

**Laptop0 → Laptop3 (192.168.10.24): ping e tracert com sucesso**

![Laptop0 → Laptop3 (192.168.10.24): ping e tracert com sucesso](./prints/07_laptop0_ping_tracert_laptop3.png)

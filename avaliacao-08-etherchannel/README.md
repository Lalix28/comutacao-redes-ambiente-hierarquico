# Avaliação 08 – Agregação de links (EtherChannel / LACP) com trunk

**Objetivo:** agregar os enlaces paralelos do ambiente hierárquico em canais lógicos (**Port-channels**):

- **2 Gbps** entre cada switch de distribuição e o seu núcleo (2 × 1 Gbps);
- **4 Gbps** entre os dois switches de núcleo (4 × 1 Gbps);
- os Port-channels operam como **trunk 802.1Q** transportando as VLANs 10 e 20;
- validação de ponta a ponta com **ping** e **tracert** entre ramos opostos da topologia.

Arquivo da simulação: [`Avaliacao08_EtherChannel_Trunk.pkt`](./Avaliacao08_EtherChannel_Trunk.pkt) (contém as Avaliações 06 + 07 + EtherChannels)

## 1. Diagrama atualizado (portas e grupos de agregação)

![Topologia – Avaliação 08](./topologia.svg)

## 2. Conceitos

- **Agregação de links (IEEE 802.3ad / 802.1AX):** várias interfaces físicas de mesma velocidade, duplex e
  configuração de switchport viram uma única interface lógica (**Port-channel**). A banda é somada
  (2 × 1 Gbps = 2 Gbps; 4 × 1 Gbps = 4 Gbps), o tráfego é **balanceado** por fluxo (hash de MAC/IP) e há
  **redundância**: se um cabo cai, o canal continua com os demais.
- **STP + EtherChannel:** o Spanning Tree enxerga o Port-channel como **um único enlace**. Assim, nenhum dos
  enlaces paralelos fica bloqueado, ao contrário do que acontecia na Avaliação 07.
- **Protocolos de negociação:**

| Protocolo | Padrão | Modos | Forma canal quando |
|---|---|---|---|
| **LACP** | Aberto (IEEE 802.3ad) | `active` / `passive` | active–active ou active–passive |
| **PAgP** | Proprietário Cisco | `desirable` / `auto` | desirable–desirable ou desirable–auto |
| Estático | — | `on` | on–on (sem negociação) |

  Foi usado **LACP em modo `active` nas duas pontas**, por ser padrão aberto e negociar ativamente o canal.
- **Trunk no Port-channel:** a configuração de trunk (`encapsulation dot1q`, `mode trunk`, `allowed vlan`) fica na
  interface lógica `Port-channel` e também é repetida nas interfaces-membro, já que todos os membros precisam ter
  configuração idêntica.

## 3. Documentação técnica

### 3.1 VLANs

| VLAN ID | Nome | Uso | Portas de acesso |
|---|---|---|---|
| 10 | `Alunos` | Computadores dos alunos | Portas **ímpares** Fa0/1, 0/3, …, 0/23 dos switches EDGE |
| 20 | `Visitantes` | Notebooks de visitantes | Portas **pares** Fa0/2, 0/4, …, 0/24 dos switches EDGE |
| 1 | `default` | Gerência / não utilizada pelos hosts | — |


### 3.2 Interfaces lógicas (Port-channels)

| Port-channel | Ponta A (membros) | Ponta B (membros) | Membros | Capacidade | Protocolo | Modo |
|---|---|---|---|---|---|---|
| **Po1** | CORE-1 Gi1/0/1–Gi1/0/4 | CORE-2 Gi1/0/1–Gi1/0/4 | 4 × 1 Gbps | **4 Gbps** | LACP active/active | trunk 10,20 |
| **Po2** | CORE-1 Gi1/1/1–Gi1/1/2 | DIST-1 Gi1/1/1–Gi1/1/2 | 2 × 1 Gbps (fibra) | **2 Gbps** | LACP active/active | trunk 10,20 |
| **Po3** | CORE-2 Gi1/1/1–Gi1/1/2 | DIST-2 Gi1/1/1–Gi1/1/2 | 2 × 1 Gbps (fibra) | **2 Gbps** | LACP active/active | trunk 10,20 |

Os enlaces de borda (DIST ↔ EDGE) têm um único cabo cada e seguem como **trunk 802.1Q simples** (Gi1/0/1–2 ↔ Gi0/1).

### 3.3 Interfaces físicas

| Enlace | Interface A | Interface B | Meio |
|---|---|---|---|
| CORE-1 ↔ CORE-2 | Gi1/0/1, Gi1/0/2, Gi1/0/3, Gi1/0/4 | Gi1/0/1, Gi1/0/2, Gi1/0/3, Gi1/0/4 | 4 × cobre 1 Gbps |
| CORE-1 ↔ DIST-1 | Gi1/1/1, Gi1/1/2 | Gi1/1/1, Gi1/1/2 | 2 × fibra 1 Gbps |
| CORE-2 ↔ DIST-2 | Gi1/1/1, Gi1/1/2 | Gi1/1/1, Gi1/1/2 | 2 × fibra 1 Gbps |
| DIST-1 ↔ EDGE-1 | Gi1/0/1 | Gi0/1 | cobre 1 Gbps |
| DIST-1 ↔ EDGE-2 | Gi1/0/2 | Gi0/1 | cobre 1 Gbps |
| DIST-2 ↔ EDGE-3 | Gi1/0/1 | Gi0/1 | cobre 1 Gbps |
| DIST-2 ↔ EDGE-4 | Gi1/0/2 | Gi0/1 | cobre 1 Gbps |
| R1 ↔ CORE-1 | Fa0/0 (192.168.10.1/24) | Gi1/0/23 | cobre (fora do escopo) |
| R1 ↔ CORE-2 | Fa0/1 | Gi1/0/23 | cobre (fora do escopo) |


### 3.4 Hosts

| Switch | Porta | Host | IP | VLAN |
|---|---|---|---|---|
| EDGE-1 | Fa0/1 | PC-1 | 192.168.10.11 | 10 – Alunos |
| EDGE-1 | Fa0/2 | NOTEBOOK-1 | 192.168.10.21 | 20 – Visitantes |
| EDGE-2 | Fa0/1 | PC-2 | 192.168.10.12 | 10 – Alunos |
| EDGE-2 | Fa0/2 | NOTEBOOK-2 | 192.168.10.22 | 20 – Visitantes |
| EDGE-3 | Fa0/1 | PC-3 | 192.168.10.13 | 10 – Alunos |
| EDGE-3 | Fa0/2 | NOTEBOOK-3 | 192.168.10.23 | 20 – Visitantes |
| EDGE-4 | Fa0/1 | PC-4 | 192.168.10.14 | 10 – Alunos |
| EDGE-4 | Fa0/2 | NOTEBOOK-4 | 192.168.10.24 | 20 – Visitantes |
| EDGE-4 | Fa0/3 | SERVER-1 | 192.168.10.100 | 10 – Alunos (porta ímpar) |


## 4. Comandos Cisco IOS (sequência completa)

Pré-requisito: configurações das Avaliações [06](../avaliacao-06-vlans-acesso/README.md) e [07](../avaliacao-07-trunk-8021q/README.md).
Configure as **duas pontas** de cada canal.

#### CORE-1

```text
enable
configure terminal
! --- Port-channel1: CORE-1 <-> CORE-2 (4 Gbps) ---
interface range gi1/0/1 - 4
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20
 channel-group 1 mode active
exit
interface port-channel 1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20
exit
! --- Port-channel2: CORE-1 <-> DIST-1 (2 Gbps) ---
interface range gi1/1/1 - 2
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20
 channel-group 2 mode active
exit
interface port-channel 2
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20
exit
end
copy running-config startup-config

! Verificacao
show etherchannel summary
show interfaces trunk
show spanning-tree vlan 10
```

#### CORE-2

```text
enable
configure terminal
! --- Port-channel1: CORE-2 <-> CORE-1 (4 Gbps) ---
interface range gi1/0/1 - 4
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20
 channel-group 1 mode active
exit
interface port-channel 1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20
exit
! --- Port-channel3: CORE-2 <-> DIST-2 (2 Gbps) ---
interface range gi1/1/1 - 2
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20
 channel-group 3 mode active
exit
interface port-channel 3
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20
exit
end
copy running-config startup-config

! Verificacao
show etherchannel summary
show interfaces trunk
show spanning-tree vlan 10
```

#### DIST-1

```text
enable
configure terminal
! --- Port-channel2: DIST-1 <-> CORE-1 (2 Gbps) ---
interface range gi1/1/1 - 2
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20
 channel-group 2 mode active
exit
interface port-channel 2
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20
exit
end
copy running-config startup-config

! Verificacao
show etherchannel summary
show interfaces trunk
show spanning-tree vlan 10
```

#### DIST-2

```text
enable
configure terminal
! --- Port-channel3: DIST-2 <-> CORE-2 (2 Gbps) ---
interface range gi1/1/1 - 2
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20
 channel-group 3 mode active
exit
interface port-channel 3
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20
exit
end
copy running-config startup-config

! Verificacao
show etherchannel summary
show interfaces trunk
show spanning-tree vlan 10
```


## 5. Testes de conectividade ponta a ponta

Caminho testado: **PC-1 → EDGE-1 → DIST-1 → Po2 → CORE-1 → Po1 → CORE-2 → Po3 → DIST-2 → EDGE-4 → PC-4**
(linha verde tracejada no diagrama).

| Origem | Destino | Comando (Desktop → Command Prompt) | Resultado esperado |
|---|---|---|---|
| PC-1 (VLAN 10) | PC-4 192.168.10.14 | `ping 192.168.10.14` | ✅ respostas (mesma VLAN) |
| PC-1 (VLAN 10) | PC-4 192.168.10.14 | `tracert 192.168.10.14` | ✅ 1 salto: destino alcançado direto |
| NOTEBOOK-1 (VLAN 20) | NOTEBOOK-4 192.168.10.24 | `ping 192.168.10.24` | ✅ respostas (mesma VLAN) |
| PC-1 (VLAN 10) | SERVER-1 192.168.10.100 | `ping 192.168.10.100` | ✅ (SERVER-1 está na VLAN 10, Fa0/3) |
| PC-1 (VLAN 10) | NOTEBOOK-4 192.168.10.24 | `ping 192.168.10.24` | ❌ falha: VLANs diferentes (isolamento correto) |

> O `tracert` mostra **um único salto** porque todo o caminho é **comutado na camada 2**: os switches não aparecem
> no tracert, já que não decrementam TTL. Para confirmar que o quadro realmente passa por distribuição e núcleo, use
> o **modo Simulation** do Packet Tracer (filtro ICMP) e acompanhe o PDU, ou rode
> `show mac address-table dynamic vlan 10` em cada switch: o MAC do PC-4 aparece aprendido pelas interfaces Po2/Po1/Po3.

Verificações nos switches:

```text
CORE-1# show etherchannel summary
Group  Port-channel  Protocol    Ports
------+-------------+-----------+----------------------------------------------
1      Po1(SU)           LACP   Gig1/0/1(P) Gig1/0/2(P) Gig1/0/3(P) Gig1/0/4(P)
2      Po2(SU)           LACP   Gig1/1/1(P) Gig1/1/2(P)

CORE-1# show interfaces trunk      -> Po1 e Po2 em trunking, 802.1q, VLANs 10,20
CORE-1# show interfaces port-channel 1   -> BW 4000000 Kbit (4 Gbps)
DIST-1# show interfaces port-channel 2   -> BW 2000000 Kbit (2 Gbps)
```

`SU` = camada 2 (S) em uso (U); `P` = porta agregada ao canal.

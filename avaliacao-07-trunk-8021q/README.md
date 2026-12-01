# Avaliação 07 – Enlaces trunk (IEEE 802.1Q) no ambiente hierárquico

**Objetivo (AVA):** configurar o entroncamento (**modo trunk**) nas portas que agrupam tráfego e interligam os switches
das camadas de **acesso, distribuição e núcleo**, garantindo que a **VLAN 10 (Alunos)** e a **VLAN 20 (Visitantes)**,
criadas na [Avaliação 06](../avaliacao-06-vlans-acesso/README.md), trafeguem por esses enlaces.

Topologia montada **conforme o diagrama do AVA**: Router0, Switch0/Switch0(1) no núcleo, Switch2/Switch3 na distribuição e Switch8, Switch8(1), Switch8(1)(1), Switch8(1)(2) no acesso, com Server0, PC0…PC3 e Laptop0…Laptop3. Todos os switches são **Switch-PT** genéricos, como no diagrama.

Arquivo da simulação: [`Avaliacao07_Trunk_8021Q.pkt`](./Avaliacao07_Trunk_8021Q.pkt). Ele contém a configuração da Avaliação 06 mais os trunks.

## 1. Diagrama atualizado

![Topologia – Avaliação 07](./topologia.svg)

## 2. Conceitos

- **Trunk:** enlace que transporta várias VLANs ao mesmo tempo no mesmo cabo físico.
- **Encapsulamento IEEE 802.1Q:** o switch insere no quadro Ethernet uma **tag de 4 bytes**: TPID `0x8100` e TCI com
  prioridade 802.1p (3 bits), DEI (1 bit) e **VLAN ID (12 bits)**. O switch vizinho lê a tag e entrega o quadro na VLAN
  correta (multiplexação de VLANs).
- **VLAN nativa:** é a única VLAN cujos quadros trafegam **sem tag** no trunk (padrão: VLAN 1). Precisa ser igual nas
  duas pontas do enlace.
- **`switchport mode trunk`** força o trunk, sem depender da negociação DTP.
- **`switchport trunk allowed vlan 10,20`** limita o trunk às VLANs da rede (poda manual). Isso reduz broadcast
  desnecessário e melhora a segurança.
- **Switch-PT e 802.1Q:** o Switch-PT só trabalha com 802.1Q, por isso não existe (nem é necessário) o comando
  `switchport trunk encapsulation dot1q`, que só aparece em switches multicamada.
- **VLANs na distribuição e no núcleo:** sem um domínio VTP, as VLANs não se propagam sozinhas. Por isso, a VLAN 10 e a
  VLAN 20 também foram **criadas e nomeadas** nos switches de distribuição e núcleo. Sem isso, os switches intermediários
  descartariam os quadros dessas VLANs.

## 3. Documentação técnica

### 3.1 VLANs

| VLAN ID | Nome | Criada em |
|---|---|---|
| 10 | `Alunos` | todos os 8 switches |
| 20 | `Visitantes` | todos os 8 switches |

### 3.2 Mapeamento das interfaces trunk

| Switch | Interfaces em trunk (allowed 10,20) | Liga a |
|---|---|---|
| Switch8, Switch8(1), Switch8(1)(1), Switch8(1)(2) | Fa0/1 | distribuição |
| Switch2 | Fa0/1, Fa1/1 | Switch8, Switch8(1) |
| Switch2 | Gi4/1, Gi5/1 | Switch0 (fibra) |
| Switch3 | Fa0/1, Fa1/1 | Switch8(1)(1), Switch8(1)(2) |
| Switch3 | Gi4/1, Gi5/1 | Switch0(1) (fibra) |
| Switch0 | Gi4/1, Gi5/1 / Gi6/1 – Gi9/1 | Switch2 (fibra) / Switch0(1) (cobre) |
| Switch0(1) | Gi4/1, Gi5/1 / Gi6/1 – Gi9/1 | Switch3 (fibra) / Switch0 (cobre) |

> Sem EtherChannel, o Spanning Tree (PVST) bloqueia os enlaces paralelos redundantes para evitar loop. Só um dos 4
> cabos entre os núcleos e um dos 2 cabos entre núcleo e distribuição encaminham tráfego. A Avaliação 08 resolve isso
> com a agregação de links.

### 3.3 Todos os enlaces físicos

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

Aplicar **depois** da Avaliação 06. Arquivo completo: [`comandos-ios.txt`](./comandos-ios.txt).

```text
!============ Switch8 ============
enable
configure terminal
! --- Uplink para a distribuicao ---
interface FastEthernet0/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20
exit
end
copy running-config startup-config

!============ Switch8(1) ============
enable
configure terminal
! --- Uplink para a distribuicao ---
interface FastEthernet0/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20
exit
end
copy running-config startup-config

!============ Switch8(1)(1) ============
enable
configure terminal
! --- Uplink para a distribuicao ---
interface FastEthernet0/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20
exit
end
copy running-config startup-config

!============ Switch8(1)(2) ============
enable
configure terminal
! --- Uplink para a distribuicao ---
interface FastEthernet0/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20
exit
end
copy running-config startup-config

!============ Switch2 ============
enable
configure terminal
! --- Criacao e nomeacao das VLANs ---
vlan 10
 name Alunos
exit
vlan 20
 name Visitantes
exit
! --- Trunks para o acesso (cobre) e para o nucleo (fibra) ---
interface FastEthernet0/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20
exit
interface FastEthernet1/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20
exit
interface GigabitEthernet4/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20
exit
interface GigabitEthernet5/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20
exit
end
copy running-config startup-config

!============ Switch3 ============
enable
configure terminal
! --- Criacao e nomeacao das VLANs ---
vlan 10
 name Alunos
exit
vlan 20
 name Visitantes
exit
! --- Trunks para o acesso (cobre) e para o nucleo (fibra) ---
interface FastEthernet0/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20
exit
interface FastEthernet1/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20
exit
interface GigabitEthernet4/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20
exit
interface GigabitEthernet5/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20
exit
end
copy running-config startup-config

!============ Switch0 ============
enable
configure terminal
! --- Criacao e nomeacao das VLANs ---
vlan 10
 name Alunos
exit
vlan 20
 name Visitantes
exit
! --- Trunks para a distribuicao (fibra Gi4/1-5/1) e entre nucleos (Gi6/1-9/1) ---
interface GigabitEthernet4/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20
exit
interface GigabitEthernet5/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20
exit
interface GigabitEthernet6/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20
exit
interface GigabitEthernet7/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20
exit
interface GigabitEthernet8/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20
exit
interface GigabitEthernet9/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20
exit
end
copy running-config startup-config

!============ Switch0(1) ============
enable
configure terminal
! --- Criacao e nomeacao das VLANs ---
vlan 10
 name Alunos
exit
vlan 20
 name Visitantes
exit
! --- Trunks para a distribuicao (fibra Gi4/1-5/1) e entre nucleos (Gi6/1-9/1) ---
interface GigabitEthernet4/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20
exit
interface GigabitEthernet5/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20
exit
interface GigabitEthernet6/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20
exit
interface GigabitEthernet7/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20
exit
interface GigabitEthernet8/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20
exit
interface GigabitEthernet9/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20
exit
end
copy running-config startup-config

! ===== Verificacao =====
show interfaces trunk
show vlan brief
```

## 5. Validação

- `show interfaces trunk` em Switch2 mostra Fa0/1, Fa1/1, Gi4/1 e Gi5/1 em **trunking**, 802.1q, VLANs permitidas `10,20`.
- `show interfaces trunk` em Switch0 mostra Gi4/1 – Gi9/1 em trunking, e `show etherchannel summary` ainda mostra
  **0 channel-groups** (a agregação é da Avaliação 08).
- Com os trunks, hosts da mesma VLAN em switches de acesso diferentes passam a se comunicar.

## Evidências

Prints feitos no Cisco Packet Tracer 9.0 com o arquivo desta pasta.

**Topologia no Packet Tracer**

![Topologia no Packet Tracer](./prints/01_topologia.png)

**Switch2 (distribuição) – show interfaces trunk**

![Switch2 (distribuição) – show interfaces trunk](./prints/02_switch2_show_interfaces_trunk.png)

**Switch0 (núcleo) – trunks Gi4/1–Gi9/1 e 0 channel-groups**

![Switch0 (núcleo) – trunks Gi4/1–Gi9/1 e 0 channel-groups](./prints/03_switch0_trunk_sem_etherchannel.png)

**Switch8 (acesso) – VLANs + uplink Fa0/1 em trunk**

![Switch8 (acesso) – VLANs + uplink Fa0/1 em trunk](./prints/04_switch8_vlan_e_trunk.png)

# Avaliação 07 – Enlaces trunk (IEEE 802.1Q) no ambiente hierárquico

**Objetivo:** configurar o modo **trunk** em todas as portas que interligam switches nas camadas de
**acesso, distribuição e núcleo**, permitindo que a **VLAN 10 (Alunos)** e a **VLAN 20 (Visitantes)**,
criadas na [Avaliação 06](../avaliacao-06-vlans-acesso/README.md), atravessem toda a rede.

Arquivo da simulação: [`Avaliacao07_Trunk_8021Q.pkt`](./Avaliacao07_Trunk_8021Q.pkt) (contém a configuração da Avaliação 06 + trunks)

## 1. Diagrama atualizado

![Topologia – Avaliação 07](./topologia.svg)

## 2. Conceitos

- **Trunk:** enlace que transporta várias VLANs ao mesmo tempo no mesmo cabo físico.
- **Encapsulamento IEEE 802.1Q:** o switch insere no quadro Ethernet uma **tag de 4 bytes** (TPID `0x8100` +
  TCI com prioridade 802.1p de 3 bits, DEI de 1 bit e **VLAN ID de 12 bits**). O switch vizinho lê a tag e
  entrega o quadro na VLAN correta (multiplexação de VLANs).
- **VLAN nativa:** a única VLAN cujos quadros trafegam **sem tag** no trunk (padrão: VLAN 1). Precisa ser igual
  nas duas pontas do enlace.
- **`switchport mode trunk`** força o trunk, sem depender da negociação DTP.
- **`switchport trunk encapsulation dot1q`** é obrigatório nos **Catalyst 3650** (núcleo e distribuição), que
  aceitam mais de um encapsulamento. Os **2960** só trabalham com 802.1Q, então nem têm esse comando.
- **`switchport trunk allowed vlan 10,20`** limita o trunk às VLANs da rede (poda manual), o que reduz broadcast
  desnecessário e melhora a segurança.
- **VLANs na distribuição e no núcleo:** sem um domínio VTP, as VLANs não se propagam sozinhas. Por isso, a VLAN 10
  e a VLAN 20 também foram **criadas e nomeadas em DIST-1/2 e CORE-1/2**. Sem isso, os switches intermediários
  descartariam os quadros dessas VLANs.

## 3. Documentação técnica

### 3.1 VLANs

| VLAN ID | Nome | Uso | Portas de acesso |
|---|---|---|---|
| 10 | `Alunos` | Computadores dos alunos | Portas **ímpares** Fa0/1, 0/3, …, 0/23 dos switches EDGE |
| 20 | `Visitantes` | Notebooks de visitantes | Portas **pares** Fa0/2, 0/4, …, 0/24 dos switches EDGE |
| 1 | `default` | Gerência / não utilizada pelos hosts | — |


### 3.2 Mapeamento das interfaces trunk

| Switch | Interfaces trunk | Destino | Encapsulamento | VLANs permitidas |
|---|---|---|---|---|
| EDGE-1 | Gi0/1 | DIST-1 Gi1/0/1 | 802.1Q | 10,20 |
| EDGE-2 | Gi0/1 | DIST-1 Gi1/0/2 | 802.1Q | 10,20 |
| EDGE-3 | Gi0/1 | DIST-2 Gi1/0/1 | 802.1Q | 10,20 |
| EDGE-4 | Gi0/1 | DIST-2 Gi1/0/2 | 802.1Q | 10,20 |
| DIST-1 | Gi1/0/1, Gi1/0/2 / Gi1/1/1, Gi1/1/2 | EDGE-1, EDGE-2 / CORE-1 | dot1q | 10,20 |
| DIST-2 | Gi1/0/1, Gi1/0/2 / Gi1/1/1, Gi1/1/2 | EDGE-3, EDGE-4 / CORE-2 | dot1q | 10,20 |
| CORE-1 | Gi1/0/1–4 / Gi1/1/1, Gi1/1/2 | CORE-2 / DIST-1 | dot1q | 10,20 |
| CORE-2 | Gi1/0/1–4 / Gi1/1/1, Gi1/1/2 | CORE-1 / DIST-2 | dot1q | 10,20 |

VLAN nativa: **1** (padrão, igual em todos os enlaces).
As portas Gi1/0/23 dos switches de núcleo, ligadas ao R1, continuam como acesso (fora do escopo).

### 3.3 Todos os enlaces físicos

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


> Os enlaces paralelos (4 entre os núcleos e 2 entre cada núcleo e sua distribuição) formam laços de camada 2.
> Nesta etapa o **Spanning Tree (PVST)** bloqueia os enlaces redundantes, e somente um de cada grupo encaminha
> tráfego. A agregação desses enlaces para usar toda a banda é feita na
> [Avaliação 08](../avaliacao-08-etherchannel/README.md).

## 4. Comandos Cisco IOS (sequência completa)

#### EDGE-1

```text
enable
configure terminal
interface gi0/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20
exit
end
copy running-config startup-config

! Verificacao
show interfaces trunk
show interfaces gi0/1 switchport
```

#### EDGE-2

```text
enable
configure terminal
interface gi0/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20
exit
end
copy running-config startup-config

! Verificacao
show interfaces trunk
show interfaces gi0/1 switchport
```

#### EDGE-3

```text
enable
configure terminal
interface gi0/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20
exit
end
copy running-config startup-config

! Verificacao
show interfaces trunk
show interfaces gi0/1 switchport
```

#### EDGE-4

```text
enable
configure terminal
interface gi0/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20
exit
end
copy running-config startup-config

! Verificacao
show interfaces trunk
show interfaces gi0/1 switchport
```

#### DIST-1

```text
enable
configure terminal
! VLANs precisam existir no switch para trafegar pelo trunk
vlan 10
 name Alunos
exit
vlan 20
 name Visitantes
exit
interface range gi1/0/1 - 2 , gi1/1/1 - 2
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20
exit
end
copy running-config startup-config

! Verificacao
show interfaces trunk
show vlan brief
```

#### DIST-2

```text
enable
configure terminal
! VLANs precisam existir no switch para trafegar pelo trunk
vlan 10
 name Alunos
exit
vlan 20
 name Visitantes
exit
interface range gi1/0/1 - 2 , gi1/1/1 - 2
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20
exit
end
copy running-config startup-config

! Verificacao
show interfaces trunk
show vlan brief
```

#### CORE-1

```text
enable
configure terminal
! VLANs precisam existir no switch para trafegar pelo trunk
vlan 10
 name Alunos
exit
vlan 20
 name Visitantes
exit
interface range gi1/0/1 - 4 , gi1/1/1 - 2
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20
exit
end
copy running-config startup-config

! Verificacao
show interfaces trunk
show vlan brief
```

#### CORE-2

```text
enable
configure terminal
! VLANs precisam existir no switch para trafegar pelo trunk
vlan 10
 name Alunos
exit
vlan 20
 name Visitantes
exit
interface range gi1/0/1 - 4 , gi1/1/1 - 2
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20
exit
end
copy running-config startup-config

! Verificacao
show interfaces trunk
show vlan brief
```


## 5. Validação

- `show interfaces trunk` em cada switch lista as portas acima em modo **on**, encapsulamento **802.1q**,
  VLAN nativa **1** e VLANs permitidas **10,20**.
- `show vlan brief` em DIST e CORE mostra as VLANs **10 Alunos** e **20 Visitantes**.
- **Ping entre ramos opostos:** PC-1 (192.168.10.11) → PC-4 (192.168.10.14) ✅ e NOTEBOOK-1 (192.168.10.21) →
  NOTEBOOK-4 (192.168.10.24) ✅. PC-1 → NOTEBOOK-4 ❌, porque estão em VLANs diferentes (isolamento esperado).

# Avaliação 06 – VLANs do tipo acesso no ambiente hierárquico

**Objetivo (AVA):** configurar duas VLANs nos switches da **camada de acesso**:

- **VLAN 10 (Alunos)** em todas as portas de acesso **ímpares**, onde estão os computadores;
- **VLAN 20 (Visitantes)** em todas as portas de acesso **pares**, onde estão os notebooks.

**Escopo:** as portas que agrupam tráfego e interligam os switches (uplink Fa0/1 de cada switch de acesso) **não** entram
nesta etapa. Elas são configuradas como trunk na [Avaliação 07](../avaliacao-07-trunk-8021q/README.md).

Topologia montada **conforme o diagrama do AVA**: Router0, Switch0/Switch0(1) no núcleo, Switch2/Switch3 na distribuição e Switch8, Switch8(1), Switch8(1)(1), Switch8(1)(2) no acesso, com Server0, PC0…PC3 e Laptop0…Laptop3. Todos os switches são **Switch-PT** genéricos, como no diagrama.

Arquivo da simulação: [`Avaliacao06_VLANs_Acesso.pkt`](./Avaliacao06_VLANs_Acesso.pkt)

## 1. Diagrama atualizado

![Topologia – Avaliação 06](./topologia.svg)

## 2. Conceitos

- **VLAN (IEEE 802.1Q)** divide um switch físico em vários domínios de broadcast lógicos. Hosts em VLANs diferentes
  não se comunicam na camada 2, mesmo ligados no mesmo switch.
- **Criação e nomeação:** no modo de configuração global, `vlan <id>` cria a VLAN no banco de VLANs (`vlan.dat`) e
  `name <nome>` dá a ela um nome descritivo.
- **Porta de acesso:** `switchport mode access` fixa a porta como acesso, sem negociação DTP, e
  `switchport access vlan <id>` define a VLAN da porta. Uma porta de acesso transporta uma única VLAN, sem tag.
- **Numeração no Switch-PT:** cada módulo ocupa um slot e tem uma porta, por isso as interfaces se chamam
  `FastEthernet<slot>/1`. "Ímpar" e "par" seguem o número do slot: Fa1/1, Fa3/1 e Fa5/1 são ímpares; Fa2/1 e Fa4/1 são pares.

## 3. Documentação técnica

### 3.1 VLANs

| VLAN ID | Nome | Uso | Portas de acesso (em cada switch de acesso) |
|---|---|---|---|
| 10 | `Alunos` | Computadores (e o servidor) | Portas **ímpares**: Fa1/1, Fa3/1, Fa5/1 |
| 20 | `Visitantes` | Notebooks | Portas **pares**: Fa2/1, Fa4/1 |
| 1 | `default` | Uplink Fa0/1 (fora do escopo desta etapa) | Fa0/1 |

### 3.2 Mapeamento das interfaces de acesso (hosts)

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

> O Server0 está na Fa3/1, que é ímpar, então ficou na VLAN 10. Fa4/1 e Fa5/1 ainda não têm host, mas já seguem o padrão.

### 3.3 Equipamentos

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

O mesmo bloco vale para **Switch8, Switch8(1), Switch8(1)(1) e Switch8(1)(2)**. A lista completa, switch por switch,
está em [`comandos-ios.txt`](./comandos-ios.txt).

```text
!============ Switch8 ============
enable
configure terminal
! --- Criacao e nomeacao das VLANs ---
vlan 10
 name Alunos
exit
vlan 20
 name Visitantes
exit
! --- VLAN 10 Alunos - portas impares (PCs / servidor) ---
interface FastEthernet1/1
 switchport mode access
 switchport access vlan 10
exit
interface FastEthernet3/1
 switchport mode access
 switchport access vlan 10
exit
interface FastEthernet5/1
 switchport mode access
 switchport access vlan 10
exit
! --- VLAN 20 Visitantes - portas pares (notebooks) ---
interface FastEthernet2/1
 switchport mode access
 switchport access vlan 20
exit
interface FastEthernet4/1
 switchport mode access
 switchport access vlan 20
exit
! Fa0/1 = uplink para a distribuicao (fica para a Avaliacao 07)
end
copy running-config startup-config
```

## 5. Validação

`show vlan brief` em qualquer switch de acesso deve exibir:

```text
VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    Fa0/1
10   Alunos                           active    Fa1/1, Fa3/1, Fa5/1
20   Visitantes                       active    Fa2/1, Fa4/1
```

Sem trunk, cada switch de acesso fica isolado. Por exemplo, PC0 e Server0 (VLAN 10, mesmo switch) se comunicam, mas
PC0 e Laptop0 (VLANs diferentes) não. A comunicação entre switches depende dos trunks da Avaliação 07.

## Evidências

Prints feitos no Cisco Packet Tracer 9.0 com o arquivo desta pasta.

**Topologia no Packet Tracer (nomes do AVA)**

![Topologia no Packet Tracer (nomes do AVA)](./prints/01_topologia.png)

**Switch8 – show vlan brief (VLAN 10 nas ímpares, VLAN 20 nas pares; sem trunk)**

![Switch8 – show vlan brief (VLAN 10 nas ímpares, VLAN 20 nas pares; sem trunk)](./prints/02_switch8_show_vlan_brief.png)

**Switch8(1)(2) – show vlan brief**

![Switch8(1)(2) – show vlan brief](./prints/03_switch8-1-2_show_vlan_brief.png)

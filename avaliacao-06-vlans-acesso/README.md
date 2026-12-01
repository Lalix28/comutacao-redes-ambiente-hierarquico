# Avaliação 06 – VLANs do tipo acesso no ambiente hierárquico

**Objetivo:** criar a **VLAN 10 (Alunos)** e a **VLAN 20 (Visitantes)** nos switches da camada de acesso
(EDGE-1 a EDGE-4) e associar as portas de acesso seguindo o padrão:

- **portas ímpares → VLAN 10 (Alunos)**, onde estão os computadores;
- **portas pares → VLAN 20 (Visitantes)**, onde estão os notebooks.

As portas de interligação entre switches (uplinks Gi0/1) **não fazem parte desta etapa**; elas são configuradas
como trunk na [Avaliação 07](../avaliacao-07-trunk-8021q/README.md).

Arquivo da simulação: [`Avaliacao06_VLANs_Acesso.pkt`](./Avaliacao06_VLANs_Acesso.pkt)

## 1. Diagrama atualizado

![Topologia – Avaliação 06](./topologia.svg)

## 2. Conceitos

- **VLAN (IEEE 802.1Q)** divide um switch físico em vários domínios de broadcast lógicos. Hosts em VLANs
  diferentes não se comunicam na camada 2, mesmo ligados no mesmo switch.
- **Criação e nomeação:** no modo de configuração global, `vlan <id>` cria a VLAN no banco de VLANs (`vlan.dat`)
  e `name <nome>` dá a ela um nome descritivo.
- **Porta de acesso:** `switchport mode access` fixa a porta como acesso (sem negociação DTP) e
  `switchport access vlan <id>` define a VLAN a que ela pertence. Uma porta de acesso transporta uma única VLAN,
  sem tag.
- **`interface range`** aplica a mesma configuração a várias portas de uma vez. O IOS aceita até 5 faixas
  separadas por vírgula em cada comando.

## 3. Documentação técnica

### 3.1 VLANs

| VLAN ID | Nome | Uso | Portas de acesso |
|---|---|---|---|
| 10 | `Alunos` | Computadores dos alunos | Portas **ímpares** Fa0/1, 0/3, …, 0/23 dos switches EDGE |
| 20 | `Visitantes` | Notebooks de visitantes | Portas **pares** Fa0/2, 0/4, …, 0/24 dos switches EDGE |
| 1 | `default` | Gerência / não utilizada pelos hosts | — |


### 3.2 Mapeamento das interfaces de acesso (hosts)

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


> Todas as 24 portas FastEthernet de cada switch EDGE seguem o padrão (ímpares → 10, pares → 20), inclusive as
> que ainda não têm host. Assim, qualquer equipamento ligado depois já cai na VLAN certa. O SERVER-1 está na
> Fa0/3, que é ímpar, então ficou na VLAN 10.

### 3.3 Equipamentos

| Camada | Dispositivo | Modelo |
|---|---|---|
| Borda (WAN) | R1 | Roteador Cisco 2811 |
| Núcleo | CORE-1, CORE-2 | Switch multicamada Catalyst 3650-24PS |
| Distribuição | DIST-1, DIST-2 | Switch multicamada Catalyst 3650-24PS |
| Acesso | EDGE-1, EDGE-2, EDGE-3, EDGE-4 | Switch Catalyst 2960-24TT |
| Hosts | PC-1…PC-4, NOTEBOOK-1…NOTEBOOK-4, SERVER-1 | PC-PT, Laptop-PT, Server-PT |


## 4. Comandos Cisco IOS (sequência completa)

Aplicar o mesmo bloco em **EDGE-1, EDGE-2, EDGE-3 e EDGE-4**.

#### EDGE-1

```text
enable
configure terminal
! --- Criacao e nomeacao das VLANs ---
vlan 10
 name Alunos
exit
vlan 20
 name Visitantes
exit
! --- VLAN 10 Alunos - portas impares (PCs) ---
interface range fa0/1 , fa0/3 , fa0/5 , fa0/7 , fa0/9
 switchport mode access
 switchport access vlan 10
interface range fa0/11 , fa0/13 , fa0/15 , fa0/17 , fa0/19
 switchport mode access
 switchport access vlan 10
interface range fa0/21 , fa0/23
 switchport mode access
 switchport access vlan 10
exit
! --- VLAN 20 Visitantes - portas pares (notebooks) ---
interface range fa0/2 , fa0/4 , fa0/6 , fa0/8 , fa0/10
 switchport mode access
 switchport access vlan 20
interface range fa0/12 , fa0/14 , fa0/16 , fa0/18 , fa0/20
 switchport mode access
 switchport access vlan 20
interface range fa0/22 , fa0/24
 switchport mode access
 switchport access vlan 20
exit
end
copy running-config startup-config

! Verificacao
show vlan brief
show interfaces fa0/1 switchport
show interfaces fa0/2 switchport
```

#### EDGE-2

```text
enable
configure terminal
! --- Criacao e nomeacao das VLANs ---
vlan 10
 name Alunos
exit
vlan 20
 name Visitantes
exit
! --- VLAN 10 Alunos - portas impares (PCs) ---
interface range fa0/1 , fa0/3 , fa0/5 , fa0/7 , fa0/9
 switchport mode access
 switchport access vlan 10
interface range fa0/11 , fa0/13 , fa0/15 , fa0/17 , fa0/19
 switchport mode access
 switchport access vlan 10
interface range fa0/21 , fa0/23
 switchport mode access
 switchport access vlan 10
exit
! --- VLAN 20 Visitantes - portas pares (notebooks) ---
interface range fa0/2 , fa0/4 , fa0/6 , fa0/8 , fa0/10
 switchport mode access
 switchport access vlan 20
interface range fa0/12 , fa0/14 , fa0/16 , fa0/18 , fa0/20
 switchport mode access
 switchport access vlan 20
interface range fa0/22 , fa0/24
 switchport mode access
 switchport access vlan 20
exit
end
copy running-config startup-config

! Verificacao
show vlan brief
show interfaces fa0/1 switchport
show interfaces fa0/2 switchport
```

#### EDGE-3

```text
enable
configure terminal
! --- Criacao e nomeacao das VLANs ---
vlan 10
 name Alunos
exit
vlan 20
 name Visitantes
exit
! --- VLAN 10 Alunos - portas impares (PCs) ---
interface range fa0/1 , fa0/3 , fa0/5 , fa0/7 , fa0/9
 switchport mode access
 switchport access vlan 10
interface range fa0/11 , fa0/13 , fa0/15 , fa0/17 , fa0/19
 switchport mode access
 switchport access vlan 10
interface range fa0/21 , fa0/23
 switchport mode access
 switchport access vlan 10
exit
! --- VLAN 20 Visitantes - portas pares (notebooks) ---
interface range fa0/2 , fa0/4 , fa0/6 , fa0/8 , fa0/10
 switchport mode access
 switchport access vlan 20
interface range fa0/12 , fa0/14 , fa0/16 , fa0/18 , fa0/20
 switchport mode access
 switchport access vlan 20
interface range fa0/22 , fa0/24
 switchport mode access
 switchport access vlan 20
exit
end
copy running-config startup-config

! Verificacao
show vlan brief
show interfaces fa0/1 switchport
show interfaces fa0/2 switchport
```

#### EDGE-4

```text
enable
configure terminal
! --- Criacao e nomeacao das VLANs ---
vlan 10
 name Alunos
exit
vlan 20
 name Visitantes
exit
! --- VLAN 10 Alunos - portas impares (PCs) ---
interface range fa0/1 , fa0/3 , fa0/5 , fa0/7 , fa0/9
 switchport mode access
 switchport access vlan 10
interface range fa0/11 , fa0/13 , fa0/15 , fa0/17 , fa0/19
 switchport mode access
 switchport access vlan 10
interface range fa0/21 , fa0/23
 switchport mode access
 switchport access vlan 10
exit
! --- VLAN 20 Visitantes - portas pares (notebooks) ---
interface range fa0/2 , fa0/4 , fa0/6 , fa0/8 , fa0/10
 switchport mode access
 switchport access vlan 20
interface range fa0/12 , fa0/14 , fa0/16 , fa0/18 , fa0/20
 switchport mode access
 switchport access vlan 20
interface range fa0/22 , fa0/24
 switchport mode access
 switchport access vlan 20
exit
end
copy running-config startup-config

! Verificacao
show vlan brief
show interfaces fa0/1 switchport
show interfaces fa0/2 switchport
```


## 5. Validação

`show vlan brief` em qualquer EDGE deve exibir:

```text
VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    Gig0/1, Gig0/2
10   Alunos                           active    Fa0/1, Fa0/3, Fa0/5, Fa0/7
                                                Fa0/9, Fa0/11, Fa0/13, Fa0/15
                                                Fa0/17, Fa0/19, Fa0/21, Fa0/23
20   Visitantes                       active    Fa0/2, Fa0/4, Fa0/6, Fa0/8
                                                Fa0/10, Fa0/12, Fa0/14, Fa0/16
                                                Fa0/18, Fa0/20, Fa0/22, Fa0/24
```

Teste rápido no mesmo switch: o ping de **PC-1 → NOTEBOOK-1** passa a **falhar**, porque eles estão em VLANs
diferentes e o isolamento funcionou. A comunicação entre switches diferentes depende dos trunks da Avaliação 07.

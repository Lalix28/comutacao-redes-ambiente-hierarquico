# Comutação de Redes Locais – Ambiente Hierárquico no Cisco Packet Tracer

Repositório com os tutoriais das atividades práticas de simulação do ambiente hierárquico
(núcleo, distribuição e acesso) da disciplina **Comutação de Redes Locais – IFRO**.

| Atividade | Tema | Tutorial | Simulação |
|---|---|---|---|
| Avaliação 06 | VLANs do tipo acesso (VLAN 10 Alunos / VLAN 20 Visitantes) | [README](avaliacao-06-vlans-acesso/README.md) | [`Avaliacao06_VLANs_Acesso.pkt`](avaliacao-06-vlans-acesso/Avaliacao06_VLANs_Acesso.pkt) |
| Avaliação 07 | Enlaces trunk IEEE 802.1Q | [README](avaliacao-07-trunk-8021q/README.md) | [`Avaliacao07_Trunk_8021Q.pkt`](avaliacao-07-trunk-8021q/Avaliacao07_Trunk_8021Q.pkt) |
| Avaliação 08 | Agregação de links (EtherChannel/LACP) + trunk | [README](avaliacao-08-etherchannel/README.md) | [`Avaliacao08_EtherChannel_Trunk.pkt`](avaliacao-08-etherchannel/Avaliacao08_EtherChannel_Trunk.pkt) |

As atividades são cumulativas: a 07 parte da configuração da 06, e a 08 parte da 07.
Simulações feitas no **Cisco Packet Tracer 9.0**.

## Topologia base

![Topologia](./avaliacao-08-etherchannel/topologia.svg)

| Camada | Dispositivo | Modelo |
|---|---|---|
| Borda (WAN) | R1 | Roteador Cisco 2811 |
| Núcleo | CORE-1, CORE-2 | Switch multicamada Catalyst 3650-24PS |
| Distribuição | DIST-1, DIST-2 | Switch multicamada Catalyst 3650-24PS |
| Acesso | EDGE-1, EDGE-2, EDGE-3, EDGE-4 | Switch Catalyst 2960-24TT |
| Hosts | PC-1…PC-4, NOTEBOOK-1…NOTEBOOK-4, SERVER-1 | PC-PT, Laptop-PT, Server-PT |

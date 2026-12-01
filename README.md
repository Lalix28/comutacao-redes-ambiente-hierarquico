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

| Camada | Dispositivo (nome no AVA) | Modelo |
|---|---|---|
| Roteamento | Router0 | Router-PT |
| Núcleo | Switch0, Switch0(1) | Switch-PT (módulos Gigabit cobre e fibra) |
| Distribuição | Switch2, Switch3 | Switch-PT (módulos Gigabit fibra) |
| Acesso | Switch8, Switch8(1), Switch8(1)(1), Switch8(1)(2) | Switch-PT |
| Hosts | Server0, PC0…PC3, Laptop0…Laptop3 | Server-PT, PC-PT, Laptop-PT |

A topologia segue o **diagrama publicado no AVA** para as Avaliações 06, 07 e 08: mesmos dispositivos, nomes e
disposição. A rede dos hosts é 192.168.10.0/24: PCs .11–.14, Laptops .21–.24, Server0 .100, gateway .1 (Router0).
Cada pasta tem uma seção **Evidências** com prints do Packet Tracer.

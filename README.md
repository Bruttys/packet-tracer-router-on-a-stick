# Packet Tracer: 6 VLANs com Router-on-a-Stick e EIGRP

Laboratório no Cisco Packet Tracer com duas sedes, **Matriz** e **Filial**. Em cada uma, o roteamento entre VLANs é feito por **subinterfaces 802.1Q** no roteador (router-on-a-stick), e as duas sedes se falam por um link serial com **EIGRP**.

## Arquivos

| Arquivo | Conteúdo |
|---|---|
| [`6-vlans-sub-interface.pkt`](6-vlans-sub-interface.pkt) | Topologia para abrir no Packet Tracer |
| [`script.txt`](script.txt) | Comandos de configuração dos switches e roteadores |

## Matriz

| VLAN | Nome | Rede | Gateway (subinterface) | Porta no switch |
|---|---|---|---|---|
| 10 | Segurança | 172.23.0.0/25 | 172.23.0.1 (`G0/0.10`) | Fa0/1 |
| 20 | Tecnologia | 172.23.0.128/25 | 172.23.0.129 (`G0/0.20`) | Fa0/2 |
| 30 | Estagiários | 172.23.1.0/25 | 172.23.1.1 (`G0/0.30`) | Fa0/3 |
| 40 | Diretoria | 172.23.1.128/25 | 172.23.1.129 (`G0/0.40`) | Fa0/4 |

Trunk entre o switch e o roteador na porta `G0/1` do switch.

## Filial

| VLAN | Nome | Rede | Gateway (subinterface) | Porta no switch |
|---|---|---|---|---|
| 50 | Gerenciamento | 172.23.3.0/24 | 172.23.3.1 (`G0/0.50`) | Fa0/5 |
| 60 | Monitoramento | 172.23.2.0/24 | 172.23.2.1 (`G0/0.60`) | Fa0/6 |

Trunk entre o switch e o roteador na porta `Fa0/2` do switch.

## WAN (EIGRP AS 20)

| Enlace | Rede | Endereços |
|---|---|---|
| Matriz ↔ Filial | 172.23.4.0/30 | Matriz `S0/3/0` .1, Filial `S0/3/1` .2 |

## Conceitos praticados

- VLANs e portas access e trunk (802.1Q)
- Router-on-a-stick com subinterfaces (`encapsulation dot1Q`)
- Sub-redes com VLSM (`/25`, `/24` e enlace `/30`)
- Roteamento dinâmico com EIGRP entre duas sedes (`no auto-summary`)

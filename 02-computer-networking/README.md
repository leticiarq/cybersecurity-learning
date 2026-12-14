# 02 — Computer Networking

## Objetivos

Explicar como dados atravessam camadas, interpretar endereços e portas, acompanhar resolução DNS e uma conexão TCP, e relacionar segmentação e controles de rede à defesa.

## OSI, TCP/IP e encapsulamento

| OSI | Exemplo de função | TCP/IP aproximado |
|---|---|---|
| 7 Aplicação | HTTP, DNS, DHCP | Aplicação |
| 6 Apresentação | Formato, codificação, TLS (quando aplicável) | Aplicação |
| 5 Sessão | Diálogo e estado | Aplicação |
| 4 Transporte | TCP, UDP, portas | Transporte |
| 3 Rede | IP, roteamento, ICMP | Internet |
| 2 Enlace | Ethernet, MAC, VLAN | Acesso à rede |
| 1 Física | Sinais e meio | Acesso à rede |

OSI é um modelo pedagógico; TCP/IP descreve a pilha usada na Internet. Encapsulamento adiciona cabeçalhos ao descer a pilha e os remove ao subir. Um firewall precisa saber em que camada opera para que sua política corresponda ao risco.

```mermaid
sequenceDiagram
  participant A as Aplicação
  participant T as TCP/UDP
  participant I as IP
  participant E as Ethernet
  A->>T: dados + porta
  T->>I: segmento + IP origem/destino
  I->>E: pacote + MAC do próximo salto
  E-->>E: bits no meio físico
  E->>I: desencapsula
  I->>T: entrega ao socket
  T->>A: dados
```

## Endereçamento e entrega

MAC identifica uma interface no domínio de enlace; IPv4/IPv6 endereçam interfaces em redes roteadas. IPv4 privado (por exemplo, RFC 1918) não é roteado globalmente; NAT traduz endereços e portas, mas não substitui firewall. CIDR representa prefixos, como `192.0.2.0/24`; subnetting separa domínios de broadcast e de política.

ARP associa IPv4 local a MAC; IPv6 usa Neighbor Discovery. DHCP fornece configuração dinâmica, incluindo gateway e DNS. ICMP transporta mensagens de controle e diagnóstico e não deve ser tratado como “apenas ping”.

## TCP, UDP e portas

| Protocolo | Propriedades | Uso típico |
|---|---|---|
| TCP | Conexão, ordenação, retransmissão, controle de congestionamento | HTTP/1.1, SSH, SMTP |
| UDP | Sem conexão e sem garantia de entrega/ordem | DNS comum, DHCP, mídia em tempo real |
| QUIC | Transporte sobre UDP com TLS integrado | HTTP/3 |

O three-way handshake (`SYN`, `SYN-ACK`, `ACK`) sincroniza números de sequência e confirma alcançabilidade. Um handshake concluído não prova que a aplicação é confiável; autenticação e autorização são camadas superiores.

## DNS e protocolos web

```mermaid
sequenceDiagram
  participant C as Cliente
  participant R as Resolver recursivo
  participant A as Autoritativo
  C->>R: consulta www.exemplo
  R->>R: verifica cache e TTL
  R->>A: consulta se necessário
  A-->>R: resposta e registros
  R-->>C: endereço com TTL
```

Registros A/AAAA mapeiam nomes para endereços; CNAME cria um alias; MX indica servidores de e-mail; NS delega autoridade; TXT transporta políticas e verificações. DNSSEC autentica respostas por assinatura, enquanto DoH/DoT protegem o transporte cliente-resolver; cada um resolve problemas diferentes.

HTTP usa métodos (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`) e códigos de status (2xx sucesso, 3xx redirecionamento, 4xx erro do cliente, 5xx erro do servidor). HTTPS é HTTP sobre TLS: oferece confidencialidade, integridade e autenticação do servidor conforme a PKI, sem corrigir autorização ou lógica de negócio.

## Controles de rede

| Controle | Decisão principal | Limitação |
|---|---|---|
| Firewall stateful | Fluxo e estado de conexões | Pode não entender o contexto da aplicação |
| Firewall stateless | Cada pacote segundo regras | Não acompanha estado de sessão |
| WAF | Requisições HTTP e padrões de aplicação | Não substitui código seguro |
| IDS | Detecta e alerta | Não bloqueia por si só |
| IPS | Detecta e pode bloquear em linha | Risco de falso positivo e indisponibilidade |
| VPN | Túnel autenticado e protegido | Não torna o endpoint confiável automaticamente |
| Proxy/reverse proxy | Intermedia cliente/servidor | Configuração errada pode ocultar origem ou expor serviço |

Segmentação por VLAN, sub-redes e políticas reduz movimento lateral. Captura de pacotes deve ser interpretada por fluxo, protocolo, horários e contexto; Wireshark e tcpdump são analisadores, enquanto Nmap é um mapeador de serviços autorizado, não uma prova de vulnerabilidade.

## Tabela rápida de portas

| Serviço | Porta padrão | Observação |
|---|---:|---|
| DNS | 53 TCP/UDP | TCP também é usado para respostas grandes e transferência |
| HTTP/HTTPS | 80/443 TCP | HTTP/3 usa QUIC sobre UDP 443 |
| SSH | 22 TCP | Administração remota autenticada |
| DHCP | 67/68 UDP | Servidor/cliente |
| LDAP/LDAPS | 389/636 TCP | Diretórios; TLS e políticas continuam necessários |
| Kerberos | 88 TCP/UDP | Autenticação de domínio |

## Perguntas de revisão

<details><summary>Por que NAT não é uma política de segurança completa?</summary>NAT traduz endereços; filtragem, autenticação, registro e segmentação são decisões separadas.</details>

<details><summary>O que o TLS não garante?</summary>Ele não garante que o usuário está autorizado nem que a aplicação não tem falhas de lógica.</details>

## Referências

- [IETF RFC 8200 — IPv6](https://www.rfc-editor.org/rfc/rfc8200)
- [IETF RFC 9293 — TCP](https://www.rfc-editor.org/rfc/rfc9293)
- [IETF RFC 1034 e 1035 — DNS](https://www.rfc-editor.org/rfc/rfc1035)
- [IETF RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
- [IETF RFC 8446 — TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446)

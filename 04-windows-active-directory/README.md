# 04 — Windows e Active Directory

## Windows e controles locais

Windows combina kernel, serviços, Win32/.NET, registro, NTFS e mecanismos de identidade. NTFS usa ACLs associadas a usuários e grupos; permissões efetivas resultam da combinação de entradas permitidas e negadas, herança e associação a grupos. UAC reduz uso cotidiano de privilégios elevados, mas não é uma fronteira absoluta contra administrador comprometido.

Processos, serviços, tarefas agendadas e Windows Defender formam parte da superfície de ataque. Windows Firewall filtra tráfego por perfil, programa, porta e direção. Hardening inclui atualizações, redução de privilégios locais, proteção de credenciais, políticas de execução e inventário de software.

## Event Viewer e logs de segurança

O Windows Event Log organiza eventos por canais; `Security` registra auditoria de autenticação, uso de privilégios e alterações de contas quando a política está habilitada. Eventos devem ser interpretados por usuário, host, horário, origem, resultado e sequência, nunca por um ID isolado. Exemplos recorrentes incluem logon bem-sucedido (4624), falho (4625), criação de processo (4688, se habilitado), criação de conta (4720) e alteração de grupo privilegiado (4728/4732).

```mermaid
flowchart LR
  P[Política de auditoria] --> E[Evento no host]
  E --> C[Coleta centralizada]
  C --> K[Correlação com identidade, rede e processo]
  K --> A[Alerta contextual]
  A --> R[Triagem e resposta]
```

Retenção, sincronização NTP, integridade e acesso restrito definem se um log suporta investigação. A ausência de evento pode indicar política desabilitada, perda de coleta ou simples ausência de atividade.

## Active Directory Domain Services

AD DS é um diretório distribuído. Um domínio possui objetos e políticas; uma floresta é o limite de segurança mais amplo e pode conter árvores; Domain Controllers hospedam cópias replicadas. O DNS do domínio publica registros necessários para localizar serviços. OUs organizam delegação e aplicação de GPOs; não são, por si só, fronteiras de segurança.

```mermaid
flowchart TD
  F[Floresta] --> T[Árvore/domínios]
  T --> DC[Domain Controllers]
  T --> OU[Organizational Units]
  OU --> U[Usuários e grupos]
  OU --> C[Computadores]
  G[GPO] --> OU
  DNS[DNS integrado] --> DC
  DNS --> K[Localização de Kerberos/LDAP]
```

Kerberos usa tickets e uma autoridade de distribuição de chaves associada ao domínio; relógio e DNS corretos são essenciais. NTLM é um mecanismo legado baseado em desafio-resposta, com limitações de proteção e exposição a relay em cenários inadequados. LDAP consulta e altera objetos; LDAPS/TLS protege transporte, mas autorização e delegação continuam necessárias.

GPOs centralizam configurações, scripts e políticas; escopo e precedência precisam ser revisados. Relações de confiança ampliam caminhos de autenticação entre domínios/forest e devem ter finalidade, direção e controles explícitos. Delegação segura separa administração de identidade, endpoints e servidores, evitando grupos privilegiados permanentes.

## Boas práticas defensivas

- inventariar contas, SPNs, grupos privilegiados e trusts;
- aplicar menor privilégio, contas administrativas separadas e PAM;
- proteger Domain Controllers, backups e chaves de recuperação;
- monitorar logons, alterações de grupos/GPOs, replicação e uso de protocolos legados;
- manter DNS, tempo, patches e auditoria coerentes;
- testar GPOs em escopo controlado antes da aplicação ampla.

## PowerShell seguro

PowerShell trata objetos e pipelines, permitindo consultar processos, serviços e eventos sem depender somente de texto. Administração segura usa módulos confiáveis, valida entradas, registra ações administrativas, restringe execução conforme política e evita armazenar credenciais em scripts.

## Perguntas de revisão

<details><summary>Por que DNS é parte do funcionamento do AD?</summary>Clientes usam registros DNS para localizar Domain Controllers e serviços; falhas de DNS podem parecer falhas de autenticação.</details>

<details><summary>Kerberos e NTLM são equivalentes?</summary>Não. Kerberos usa tickets e depende de domínio, DNS e tempo; NTLM é legado e tem propriedades defensivas diferentes.</details>

## Referências

- [Microsoft Learn — Active Directory Domain Services](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview)
- [Microsoft Learn — Windows Event Log](https://learn.microsoft.com/en-us/windows/win32/eventlog/event-logging)
- [Microsoft Learn — PowerShell Security](https://learn.microsoft.com/en-us/powershell/scripting/security/overview)
- [MITRE ATT&CK — Windows](https://attack.mitre.org/matrices/enterprise/windows/)

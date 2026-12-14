# 12 — Identity and Access Management

## AAA e ciclo de identidade

Identificação declara uma identidade; autenticação apresenta evidência; autorização decide ação e recurso; accountability liga a decisão a uma identidade e registro. IAM administra o ciclo de ingresso, mudança, revisão e desligamento, com menor privilégio e segregação de funções.

| Modelo | Decisão baseada em | Uso típico |
|---|---|---|
| DAC | Dono do recurso | Compartilhamento flexível |
| MAC | Rótulo e política central | Ambientes com classificação rígida |
| RBAC | Papel/função | Administração por responsabilidades |
| ABAC | Atributos e contexto | Políticas finas e dinâmicas |

MFA combina fatores independentes; SSO reduz repetição de login, mas concentra impacto no provedor. Federação permite confiar em um IdP por protocolo e metadados, sem compartilhar senha entre serviços.

## Protocolos

LDAP é protocolo de diretório; Kerberos autentica por tickets em domínios; SAML transporta assertions entre IdP e Service Provider; OAuth 2.0 delega autorização; OIDC acrescenta autenticação e claims de identidade. OAuth não é automaticamente login.

## Contas privilegiadas e governança

PAM reduz exposição de contas administrativas por cofre, elevação just-in-time, gravação e revisão. Políticas de senha devem considerar comprimento, bloqueio, recuperação e senhas comprometidas; rotação arbitrária pode incentivar reutilização. Revisões de acesso precisam de dono, evidência e periodicidade, incluindo contas de serviço e chaves.

## Referências cruzadas

Detalhes de sessões, MFA, recuperação e JWT ficam em [segurança web/autenticação](../07-web-application-security/authentication/README.md). Conceitos de Kerberos, NTLM, AD e GPO ficam em [Windows e AD](../04-windows-active-directory/README.md). Essa separação evita duplicação e mantém cada decisão no contexto certo.

## Perguntas

<details><summary>SSO elimina autenticação?</summary>Não; centraliza a autenticação e a federação, aumentando a importância de proteger o IdP e seus fluxos.</details>

<details><summary>RBAC e ABAC competem sempre?</summary>Não. Papéis podem ser atributos ou uma camada de política, e sistemas reais combinam modelos.</details>

## Referências

- [NIST SP 800-63B — Authentication](https://pages.nist.gov/800-63-3/sp800-63b.html)
- [OAuth 2.0 RFC 6749](https://www.rfc-editor.org/rfc/rfc6749)
- [OpenID Connect](https://openid.net/developers/how-connect-works/)
- [Microsoft Entra IAM documentation](https://learn.microsoft.com/en-us/entra/identity/)

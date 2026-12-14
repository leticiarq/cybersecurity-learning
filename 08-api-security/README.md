# 08 — API Security

## Fundamentos

Uma API expõe recursos e operações por endpoints. REST usa semântica HTTP e representações, frequentemente JSON; isso não define autenticação nem autorização. O contrato deve declarar tipos, erros, limites e versão, enquanto o servidor valida tudo que o cliente envia.

## Identidade e autorização

API keys identificam aplicações, não necessariamente pessoas; devem ter escopo, rotação e proteção. OAuth 2.0 delega autorização por tokens e scopes; OpenID Connect acrescenta identidade sobre OAuth. JWT é formato, não política: validar assinatura, `iss`, `aud`, tempo, algoritmo e escopo antes da autorização.

| Falha | Pergunta defensiva |
|---|---|
| BOLA (API1:2023) | O sujeito pode acessar este objeto específico? |
| BFLA (API5:2023) | O sujeito pode executar esta função administrativa? |
| Property-level authorization | Pode ler e alterar cada campo retornado? |
| Resource exhaustion | Há limites por identidade, operação e custo? |
| Unsafe consumption | Dados de APIs parceiras são tratados como não confiáveis? |

Rate limiting, quotas, paginação limitada, validação de schema, timeouts e circuit breakers reduzem abuso e indisponibilidade. API Gateway centraliza roteamento, autenticação preliminar, métricas e políticas, mas a autorização de recurso continua no serviço.

## Observabilidade e ciclo de vida

Registre identidade técnica, endpoint, resultado, latência, correlação e decisão de autorização sem registrar tokens ou dados desnecessários. Inventário inclui endpoints sombra, versões antigas, documentação e dependências externas. Mudanças de contrato exigem revisão de segurança e de compatibilidade.

## OWASP API Security Top 10:2023

Esta base adota a edição 2023 do projeto: API1 BOLA; API2 Broken Authentication; API3 Broken Object Property Level Authorization; API4 Unrestricted Resource Consumption; API5 Broken Function Level Authorization; API6 Unrestricted Access to Sensitive Business Flows; API7 SSRF; API8 Security Misconfiguration; API9 Improper Inventory Management; API10 Unsafe Consumption of APIs.

## Perguntas

<details><summary>Uma API key é autenticação de usuário?</summary>Normalmente identifica uma aplicação ou consumidor; identidade humana, autorização e accountability exigem controles adicionais.</details>

<details><summary>Por que gateway não resolve BOLA?</summary>BOLA depende do objeto e do sujeito; o serviço que conhece essa relação precisa autorizar a operação.</details>

## Referências

- [OWASP API Security Top 10:2023](https://api-security.owasp.org/editions/2023/en/0x00-header/)
- [OAuth 2.0 — RFC 6749](https://www.rfc-editor.org/rfc/rfc6749)
- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html)
- [OWASP REST Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html)

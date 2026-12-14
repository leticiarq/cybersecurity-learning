# 07 — Web Application Security

## Modelo de aplicação

Uma aplicação web combina navegador/cliente, servidor, armazenamento, identidade, dependências e serviços externos. HTTP define mensagens e semântica; HTTPS acrescenta TLS. Cookies carregam estado entre requisições; sessões são estado no servidor ou referências a ele; tokens como JWT transportam claims assinadas, mas não são automaticamente confidenciais.

```mermaid
sequenceDiagram
  participant B as Navegador
  participant W as Reverse proxy/WAF
  participant A as Aplicação
  participant D as Banco/serviço
  B->>W: HTTPS request + cookie/token
  W->>A: requisição filtrada
  A->>D: consulta autorizada
  D-->>A: dados
  A-->>B: resposta + headers
```

Same-Origin Policy limita leitura entre origens; CORS define exceções por cabeçalhos e não é controle de autenticação. CSP restringe fontes e reduz impacto de XSS; `HttpOnly`, `Secure` e `SameSite` protegem cookies, mas não substituem gestão de sessão e CSRF.

## OWASP Top 10:2025

Esta base adota a edição oficial **OWASP Top 10:2025**, publicada no portal do projeto. As categorias são riscos de conscientização, não uma taxonomia completa nem uma lista de exploits.

| Categoria | Ideia central e prevenção |
|---|---|
| A01 Broken Access Control | Aplicar autorização no servidor, por recurso e ação; negar por padrão. |
| A02 Security Misconfiguration | Baselines, configuração segura, headers e remoção de defaults. |
| A03 Software Supply Chain Failures | Inventário, revisão de dependências, SBOM e integridade da cadeia. |
| A04 Cryptographic Failures | Classificar dados, usar algoritmos/protocolos atuais e gerir chaves. |
| A05 Injection | Separar dados de comandos com APIs parametrizadas e validação contextual. |
| A06 Insecure Design | Threat modeling, requisitos de abuso e controles de negócio. |
| A07 Authentication Failures | MFA, sessões, recuperação e políticas resistentes a enumeração. |
| A08 Software or Data Integrity Failures | Verificar origem, assinatura e processo de atualização. |
| A09 Security Logging and Alerting Failures | Eventos úteis, proteção, correlação e resposta testável. |
| A10 Mishandling of Exceptional Conditions | Erros previsíveis, estados atômicos e falha segura. |

Categorias oficiais diferem de técnicas específicas. SQL injection, XSS, CSRF, SSRF, path traversal, IDOR/BOLA, upload inseguro e desserialização são classes/técnicas que podem contribuir para categorias diferentes.

## Vulnerabilidades específicas

- **SQL injection:** entrada influencia a consulta; usar queries parametrizadas, contas de banco mínimas e validação sem concatenar comandos.
- **XSS:** dados não confiáveis viram script no contexto errado; output encoding contextual, sanitização quando necessária e CSP reduzem risco.
- **CSRF:** navegador envia credencial ambientada em requisição forjada; tokens anti-CSRF, SameSite e verificação de origem ajudam.
- **SSRF:** servidor busca destino controlado indiretamente; egress restrito, allowlist e validação de resolução protegem metadados e rede interna.
- **Broken access control/IDOR:** identificador previsível não deve decidir acesso; autorização precisa comparar sujeito, recurso e ação.
- **Path traversal:** caminho controlado alcança fora da área prevista; usar APIs de caminho, canonicalização e diretórios permitidos.
- **Desserialização insegura:** dados controlam reconstrução de objetos; formatos simples, tipos permitidos e integridade reduzem impacto.
- **Upload:** nome, tipo, tamanho e armazenamento precisam ser controlados; conteúdo não deve ser executável por padrão.
- **Componentes e cadeia de suprimentos:** origem, versão, transitividade e atualização fazem parte do risco.

## Revisão segura

Revisão de código procura fronteiras de confiança, validação, autorização, erros, segredos, concorrência e dependências. Remediação deve tratar causa, adicionar teste de regressão e verificar telemetria. Exemplos aqui são conceituais e não incluem payloads nem procedimentos reproduzíveis de comprometimento.

## Perguntas de revisão

<details><summary>Por que WAF não substitui correção de SQL injection?</summary>WAF é uma camada de detecção/mitigação sujeita a bypass e falso positivo; a correção estrutural é separar dados da consulta.</details>

<details><summary>CORS autentica requisições?</summary>Não. CORS controla leitura por navegadores; autenticação e autorização continuam sendo decisões da aplicação.</details>

## Referências

- [OWASP Top 10:2025](https://top10.owasp.org/2025/)
- [OWASP Application Security Verification Standard](https://owasp.org/www-project-application-security-verification-standard/)
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [Conteúdo autoral de autenticação](authentication/README.md)

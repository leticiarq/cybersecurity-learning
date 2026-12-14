# 14 — DevSecOps e Software Security

## Segurança no ciclo de desenvolvimento

SSDLC distribui segurança por requisitos, design, implementação, teste, entrega e operação. Shift left antecipa feedback; Security by Design modela abuso e controles; Security by Default escolhe configuração segura sem exigir ação especial do usuário. Nenhum desses conceitos elimina revisão operacional.

## Técnicas e ferramentas

| Técnica | Examina | Limitação |
|---|---|---|
| SAST | Código/AST sem executar | Contexto de runtime e falsos positivos |
| DAST | Aplicação em execução | Cobertura depende de fluxos e ambiente |
| IAST | Instrumentação durante testes | Custo e dependência de instrumentação |
| SCA | Dependências e licenças | Não prova ausência de falha própria |
| Secret scanning | Padrões/entropia de segredos | Pode perder formatos ou gerar ruído |
| SBOM | Componentes e versões | Inventário não garante correção |

Semgrep, Bandit, Trivy, Gitleaks e analisadores de dependências são exemplos de categorias de ferramentas, não um pipeline pronto. O resultado deve ser triado, validado e ligado a proprietário e correção.

## Cadeia de suprimentos e CI/CD

Git deve proteger branches, revisão, tokens e histórico. Pipelines precisam de identidade mínima, runners isolados, dependências verificadas, segredos fora de logs, artefatos assinados e promoção rastreável. SBOM facilita resposta quando uma vulnerabilidade é divulgada.

Containers isolam processos por namespaces/cgroups, mas compartilham kernel; imagem mínima, usuário não root, capabilities reduzidas, secrets fora da imagem e registry confiável reduzem risco. Segurança Docker não substitui segurança do host e do orquestrador.

## Aplicações e observabilidade

Secure coding usa validação contextual, queries parametrizadas, autorização no servidor, tratamento de erros e logs redigidos. Django oferece CSRF, ORM e middleware, mas configuração e lógica continuam responsabilidade da aplicação. Testes de regressão devem preservar correções; observabilidade liga requests, identidade, erros e eventos sem expor dados sensíveis.

## Referências

- [NIST SSDF SP 800-218](https://csrc.nist.gov/pubs/sp/800/218/final)
- [OWASP SAMM](https://owaspsamm.org/)
- [Docker Engine Security](https://docs.docker.com/engine/security/)
- [SLSA](https://slsa.dev/)
- [CycloneDX SBOM](https://cyclonedx.org/)

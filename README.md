# Cybersecurity Knowledge Base

Base de conhecimento teórica em cibersegurança, organizada para estudo progressivo, revisão técnica e consulta. O conteúdo explica fundamentos, mecanismos, decisões de segurança, limitações e relações entre áreas; não é um catálogo de ferramentas nem um repositório de laboratórios.

## Escopo

Este repositório contém anotações autorais, tabelas, diagramas e pequenos exemplos didáticos. Laboratórios, CTFs, projetos, automações ofensivas e write-ups pertencem a outros espaços. O diretório [`archive/`](archive/) preserva material prático histórico que não faz parte da trilha atual.

## Trilha de estudo

```mermaid
flowchart LR
  F[01 Fundamentos] --> N[02 Redes]
  N --> L[03 Linux]
  N --> W[04 Windows e AD]
  F --> C[05 Criptografia]
  F --> S[06 Programação e scripting]
  C --> Web[07 Segurança web]
  S --> Web
  Web --> API[08 Segurança de APIs]
  Web --> VM[09 Gestão de vulnerabilidades]
  W --> D[11 Defesa e resposta]
  L --> D
  N --> D
  S --> DS[14 DevSecOps]
  VM --> DS
  D --> AI[16 IA e cibersegurança]
```

### P0 — fundamentos essenciais

- [01 — Security Fundamentals](01-security-fundamentals/README.md)
- [02 — Computer Networking](02-computer-networking/README.md)
- [03 — Linux](03-linux/README.md)
- [04 — Windows e Active Directory](04-windows-active-directory/README.md)
- [05 — Cryptography](05-cryptography/README.md)
- [06 — Programming and Scripting](06-programming-scripting/README.md)
- [07 — Web Application Security](07-web-application-security/README.md)
- [09 — Vulnerability Management](09-vulnerability-management/README.md)
- [16 — Artificial Intelligence and Cybersecurity](16-artificial-intelligence/README.md)

### P1 — diferenciais relevantes

- [08 — API Security](08-api-security/README.md)
- [10 — Penetration Testing Fundamentals](10-penetration-testing/README.md)
- [11 — Defensive Security](11-defensive-security/README.md)
- [12 — Identity and Access Management](12-identity-access-management/README.md)
- [14 — DevSecOps e Software Security](14-devsecops-software-security/README.md)
- [15 — Cloud Security](15-cloud-security/README.md)

### P2 — complementares

- [13 — Digital Forensics](13-digital-forensics/README.md)
- [17 — Governance, Risk and Compliance](17-governance-risk-compliance/README.md)

## Navegação por assunto

- O conteúdo autoral de autenticação, sessões, MFA, senhas e JWT está em [07/web application security/authentication](07-web-application-security/authentication/README.md).
- A cobertura detalhada dos requisitos e o estado de manutenção estão em [docs/coverage-matrix.md](docs/coverage-matrix.md).
- As fontes oficiais adotadas estão em [docs/references.md](docs/references.md).
- O material prático histórico foi preservado em [`archive/practical-jwt`](archive/practical-jwt/README.md), sem link na trilha teórica.

## Como usar

Comece por 01 e 02, avance para sistemas operacionais e criptografia, e use os módulos web, APIs, vulnerabilidades e defesa para conectar os conceitos. Cada módulo termina com perguntas de revisão quando o assunto se beneficia delas. As explicações não representam uma declaração de domínio profissional: documentar um tema significa torná-lo estudável e verificável.

## Referências e finalidade

As fontes priorizam OWASP, NIST, MITRE, CISA, FIRST, IETF/RFCs, Microsoft Learn, GNU, Python, Docker, Kubernetes e CIS. Este material é educacional; qualquer teste técnico deve ocorrer somente em ativos próprios ou com autorização explícita e escopo definido.

## Licença e manutenção

Não há licença nova declarada nesta etapa. Ao incorporar conteúdo externo, mantenha atribuição e consulte a licença da fonte. A matriz de cobertura registra lacunas futuras para evitar que a expansão reduza a profundidade dos módulos essenciais.

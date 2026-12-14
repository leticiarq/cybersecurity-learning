# 10 — Penetration Testing Fundamentals

Pentest é uma avaliação autorizada que usa perspectiva adversarial para responder a perguntas de risco. Não é sinônimo de scanner, auditoria ou garantia de ausência de vulnerabilidades.

## Escopo e autorização

Rules of Engagement documenta ativos, horários, técnicas permitidas, contatos, limites, tratamento de dados, interrupção e evidências. Black box fornece pouca informação; white box fornece contexto amplo; gray box combina conhecimento parcial. A autorização deve existir antes de qualquer teste e abranger terceiros e nuvem envolvidos.

## Fases conceituais

```mermaid
flowchart LR
  P[Planejamento e escopo] --> R[Reconhecimento autorizado]
  R --> T[Modelagem e testes]
  T --> E[Evidências mínimas]
  E --> F[Findings e risco]
  F --> Rel[Relatório técnico/executivo]
  Rel --> Ret[Reteste e encerramento]
```

PTES e OWASP WSTG oferecem estruturas; a metodologia precisa ser adaptada ao risco e à autorização. Ferramentas de descoberta, proxy, scanner e análise ajudam a coletar evidência, mas não substituem julgamento nem devem ser usadas fora do escopo.

## Findings e relatórios

Um finding liga condição, evidência reproduzível dentro do ambiente autorizado, impacto, probabilidade, severidade contextual, ativos afetados, limitação e recomendação. Relatório executivo comunica exposição e decisão; relatório técnico permite remediação. Reteste verifica se a causa foi corrigida e procura regressão, não reabre escopo indefinidamente.

## Limites

Um pentest é amostra temporal: pode não cobrir contas, configurações, dependências ou ataques que não fazem parte do escopo. Não publicar dados obtidos, não persistir acesso e interromper ao atingir limite são responsabilidades profissionais.

## Referências

- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [Penetration Testing Execution Standard](http://www.pentest-standard.org/)
- [NIST SP 800-115](https://csrc.nist.gov/pubs/sp/800/115/final)

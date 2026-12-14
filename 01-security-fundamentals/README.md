# 01 — Security Fundamentals

## Objetivos de aprendizagem

Ao terminar este módulo, devo conseguir distinguir ativo, ameaça, vulnerabilidade, risco e impacto; escolher controles coerentes com um cenário; e explicar por que segurança é uma propriedade de pessoas, processos e tecnologia.

## Segurança da informação e cibersegurança

Segurança da informação protege informação em qualquer suporte. Cibersegurança concentra-se nos sistemas digitais, redes, dispositivos, aplicações e serviços que processam ou transportam essa informação. As áreas se sobrepõem: uma indisponibilidade de serviço é um evento técnico e também pode ser um impacto de negócio.

### CIA, autenticidade e não repúdio

| Propriedade | Pergunta | Exemplo de controle |
|---|---|---|
| Confidencialidade | Quem pode ler? | Criptografia e controle de acesso |
| Integridade | O conteúdo foi alterado? | Hash, assinatura, revisão e logs |
| Disponibilidade | Está acessível quando necessário? | Redundância e recuperação |
| Autenticidade | A entidade é quem afirma ser? | MFA e certificados |
| Não repúdio | Há evidência confiável da ação? | Assinatura, identidade forte e registros protegidos |

Nenhuma propriedade é absoluta. Criptografar um banco ajuda na confidencialidade em repouso, mas não corrige uma conta administrativa excessiva; redundância melhora disponibilidade, mas pode replicar dados indevidamente.

## Ameaça, vulnerabilidade, risco e impacto

Um ativo tem valor para alguém. Uma ameaça é uma causa potencial de evento adverso; uma vulnerabilidade é uma condição que pode ser explorada; risco combina probabilidade e consequência; impacto descreve o dano quando o evento ocorre. O risco orienta decisão, não é sinônimo de vulnerabilidade.

```mermaid
flowchart LR
  A[Ativo] --> V[Vulnerabilidade]
  T[Ameaça] --> E[Evento]
  V --> E
  E --> I[Impacto]
  I --> R[Risco: probabilidade x impacto]
  R --> C[Tratamento: reduzir, transferir, evitar ou aceitar]
```

Superfície de ataque é o conjunto de pontos expostos; vetor de ataque é o caminho ou técnica usada para alcançar um alvo. Inventário de ativos e modelagem de ameaças tornam essas abstrações observáveis.

## Controles e princípios

Controles preventivos reduzem a chance do evento; detectivos aumentam a chance de perceber; corretivos limitam ou recuperam o impacto. A mesma medida pode ter mais de uma função, dependendo do desenho.

| Dimensão | Exemplos |
|---|---|
| Física | Catraca, sala restrita, energia redundante |
| Administrativa | Política, treinamento, segregação de funções |
| Técnica | MFA, firewall, EDR, criptografia |

Least privilege concede somente o acesso necessário, pelo tempo necessário. Segregação de funções evita que uma única identidade controle todas as etapas críticas. Defense in Depth combina camadas independentes; Zero Trust trata cada acesso como uma decisão contextual, sem confiança implícita por localização de rede.

## Engenharia social, threat modeling e STRIDE

Engenharia social explora confiança, urgência e contexto humano. Prevenção combina cultura, verificação fora de banda, MFA resistente a phishing e processos que não dependam de segredo compartilhado por telefone.

Threat modeling começa por ativos, limites de confiança, fluxos e objetivos de segurança. STRIDE organiza ameaças em Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service e Elevation of Privilege. O método ajuda a perguntar “o que pode dar errado?” antes da implementação; não substitui teste, monitoração nem análise de risco de negócio.

## Ofensiva, defensiva e ética

Red Team simula adversários dentro de regras autorizadas; Blue Team previne, detecta e responde; Purple Team facilita aprendizado entre os dois. Pentest, auditoria e pesquisa têm escopos diferentes. Sem autorização, uma técnica tecnicamente correta continua sendo uma ação indevida.

## Perguntas de revisão

<details><summary>Qual é a diferença entre vulnerabilidade e risco?</summary>Vulnerabilidade é uma condição explorável; risco considera a probabilidade e o impacto de um evento que a explore.</details>

<details><summary>Por que defense in depth não significa duplicar a mesma ferramenta?</summary>Porque camadas com mecanismos e pontos de falha diferentes reduzem a dependência de um único controle.</details>

<details><summary>O que Zero Trust elimina?</summary>Ele elimina confiança implícita; não elimina identidade, autorização, segmentação ou avaliação contínua.</details>

## Referências

- [NIST CSF 2.0](https://www.nist.gov/publications/nist-cybersecurity-framework-csf-20)
- [NIST SP 800-30 — Risk Assessment](https://csrc.nist.gov/pubs/sp/800/30/r1/final)
- [OWASP Threat Modeling](https://owasp.org/www-community/Threat_Modeling)
- [CISA — Zero Trust Maturity Model](https://www.cisa.gov/resources-tools/resources/zero-trust-maturity-model)

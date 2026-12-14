# 16 — Artificial Intelligence and Cybersecurity

## Dois problemas diferentes

1. **IA como apoio à cibersegurança:** classificar eventos, resumir logs, sugerir prioridades, detectar anomalias, apoiar fraude e documentação.
2. **Segurança de sistemas de IA:** proteger dados, modelos, prompts, ferramentas, cadeia de suprimentos e saídas contra abuso.

Confundir os dois leva a controles errados. Um classificador pode ajudar o SOC, mas também introduzir vazamento de dados, viés ou confiança excessiva.

## Fundamentos para avaliação

Aprendizado supervisionado usa exemplos rotulados; não supervisionado procura estrutura/anomalias. Classificação produz classes; detecção de anomalias identifica desvios do comportamento esperado. Matriz de confusão separa verdadeiros/falsos positivos e negativos. Precision mede a proporção de alertas positivos corretos; recall mede cobertura dos positivos; F1 equilibra ambos.

```mermaid
flowchart LR
  D[Dados e contexto] --> M[Modelo/LLM]
  M --> S[Saída ou score]
  S --> H[Validação humana]
  H --> A[Decisão de segurança]
  A --> F[Feedback e monitoramento de drift]
  F --> D
```

No SOC, custo de falso negativo e falso positivo depende do caso. Um modelo precisa de baseline, avaliação fora da amostra, explicação proporcional ao risco, monitoramento de drift e processo para contestar a recomendação. LLMs podem alucinar, vazar contexto e interpretar instruções maliciosas.

## Aplicações defensivas

Triagem de alertas, agrupamento de eventos, extração de indicadores, classificação de mensagens suspeitas, priorização de vulnerabilidades e rascunho de relatórios são usos de apoio. A saída deve ser revisada, rastreável e separada da ação automática de alto impacto.

## Segurança de aplicações de IA

Prompt injection tenta alterar instruções por conteúdo não confiável; defesas incluem separar dados de instruções, limitar ferramentas, validar saída e aplicar autorização fora do modelo. Data poisoning contamina treinamento; supply chain inclui modelos, datasets e plugins. Exposição de informações sensíveis exige minimização, retenção, redaction e controle de acesso.

OWASP Top 10 for LLM Applications e MITRE ATLAS ajudam a organizar ameaças; NIST AI RMF estrutura governança, medição e gestão de risco. São referências complementares, não garantia de segurança.

## Referências

- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)
- [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/)
- [MITRE ATLAS](https://atlas.mitre.org/)
- [NIST AI 100-2 — Adversarial Machine Learning](https://csrc.nist.gov/pubs/ai/100/2/e2023/final)

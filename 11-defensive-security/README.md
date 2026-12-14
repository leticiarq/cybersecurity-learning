# 11 — Defensive Security

## Operação de defesa

Blue Team mantém prevenção, detecção e resposta; Red Team simula adversário; Purple Team transforma resultados em melhorias verificáveis. Um SOC recebe telemetria, normaliza eventos, investiga alertas e coordena resposta.

| Componente | Função | Limitação |
|---|---|---|
| SIEM | Centraliza, normaliza e correlaciona logs | Qualidade depende de fontes e regras |
| SOAR | Orquestra tarefas e respostas | Automação errada amplia impacto |
| EDR | Telemetria e resposta em endpoint | Visibilidade limitada fora do agente |
| XDR | Correlação entre domínios | Integração e contexto variam |
| IDS/IPS | Detecção/bloqueio de tráfego | Criptografia e evasão reduzem visibilidade |

Evento é ocorrência observada; alerta é resultado de regra/analítica; incidente é evento confirmado ou suspeito que requer resposta. IOC é artefato associado a comprometimento; IOA descreve comportamento ou sequência de ataque. Nenhum indicador prova sozinho a causa.

## Detecção e investigação

Uma regra boa declara fonte, condição, contexto, severidade, supressão e ação esperada. Correlação junta identidade, endpoint, rede, DNS, processo e tempo. Threat hunting formula hipótese e procura sinais fracos; não é apenas esperar alertas.

MITRE ATT&CK organiza técnicas adversárias observadas; Cyber Kill Chain oferece uma narrativa de etapas. Ambos apoiam cobertura e comunicação, mas não são playbooks completos.

## Incident Response e continuidade

Preparação, identificação, contenção, erradicação, recuperação e lições aprendidas formam um ciclo. Contenção pode ser curta (bloquear) ou longa (segmentar enquanto investiga). RTO é tempo objetivo para recuperar; RPO é perda de dados aceitável. Backups devem ser testados, protegidos e separados do domínio comprometível.

## Relação entre camadas

```mermaid
flowchart TD
  N[Fluxo de rede] --> L[Logs de firewall/DNS/HTTP]
  O[Endpoint e SO] --> E[Eventos de processo/autenticação]
  I[Identidade] --> E
  L --> S[SIEM e correlação]
  E --> S
  S --> A[Alerta contextual]
  A --> IR[Triagem, contenção, recuperação]
```

## Referências

- [NIST SP 800-61 Rev. 2](https://csrc.nist.gov/pubs/sp/800/61/r2/final)
- [MITRE ATT&CK](https://attack.mitre.org/)
- [CISA Incident Response](https://www.cisa.gov/topics/cyber-threats-and-advisories/incident-response)
- [NIST SP 800-92 — Log Management](https://csrc.nist.gov/pubs/sp/800/92/final)

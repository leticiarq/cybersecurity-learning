# 13 — Digital Forensics

## Fundamentos

Computação forense busca preservar, analisar e comunicar evidências digitais de forma repetível. Evidência pode ser arquivo, log, memória, metadado ou tráfego. Dados voláteis (processos, conexões, memória) mudam mais rapidamente que dados não voláteis (disco, backups), e a ordem de coleta afeta o resultado.

## Cadeia de custódia e integridade

Registre quem coletou, quando, de onde, com qual método, onde armazenou, quem acessou e quais transformações ocorreram. Hashes documentam integridade de uma cópia; não provam autoria, contexto ou ausência de manipulação anterior. Trabalhe em cópias, com acesso controlado e relógios registrados.

## Análise e limitações

Sistemas de arquivos, logs, histórico, metadados e memória podem formar uma linha do tempo. Tráfego de rede mostra comunicação observada, não necessariamente o conteúdo após criptografia. Ferramentas automatizadas aceleram triagem, mas falsos positivos, anti-forensics, retenção curta e relógios incorretos limitam conclusões.

```mermaid
flowchart LR
  I[Identificar] --> P[Preservar]
  P --> C[Coletar e registrar]
  C --> A[Analisar cópias]
  A --> T[Construir timeline]
  T --> R[Relatar evidências e limites]
```

## Referências

- [NIST SP 800-86 — Integrating Forensic Techniques](https://csrc.nist.gov/pubs/sp/800/86/final)
- [NIST SP 800-101 Rev. 1 — Mobile Device Forensics](https://csrc.nist.gov/pubs/sp/800/101/r1/final)
- [RFC 3227 — Evidence Collection](https://www.rfc-editor.org/rfc/rfc3227)

# 06 — Programming and Scripting

## Objetivos

Aprender fundamentos suficientes de Python, Bash e PowerShell para ler dados, consultar logs e automatizar tarefas administrativas com validação, rastreabilidade e menor privilégio. Os exemplos são pequenos e conceituais; este módulo não hospeda projetos ou ferramentas completas.

## Python

Tipos (`str`, `int`, `bool`, listas, dicionários), condicionais, laços, funções e exceções formam a base. Para segurança, separar entrada, transformação e saída facilita validação. `pathlib` trata caminhos; `json` e `csv` lidam com formatos; `argparse` documenta argumentos; `re` ajuda a localizar padrões, sem substituir um parser adequado; `hashlib` calcula hashes de integridade, não senhas.

```python
from pathlib import Path

for line in Path("events.log").read_text(encoding="utf-8").splitlines():
    if "authentication failure" in line.lower():
        print(line)
```

Em código real, validar codificação, tamanho, permissões, erros de I/O e origem do arquivo. HTTP deve usar clientes que validem TLS, limites de tempo, redirecionamentos e tamanho de resposta. Dependências precisam de versões fixadas, revisão e atualização.

## Bash

Scripts Shell compõem utilitários por pipes; variáveis, parâmetros, condicionais, laços e funções permitem automação simples. Códigos de saída representam sucesso/falha e devem ser tratados.

```bash
#!/usr/bin/env bash
set -euo pipefail

log_file="${1:?informe o arquivo de log}"
grep -F "authentication failure" -- "$log_file"
```

Aspas evitam divisão de palavras e globbing inesperado; `grep -F` trata texto literal; `--` separa opções de caminhos. Não montar comandos com entrada de usuário nem usar `eval`. Para dados estruturados, prefira ferramenta que conheça o formato.

## PowerShell

Cmdlets retornam objetos, e não apenas texto. O pipeline permite filtrar propriedades, selecionar campos e exportar dados. `Get-WinEvent`, `Get-Process`, `Get-Service` e `Get-ChildItem` são exemplos de leitura administrativa; scripts devem validar parâmetros, usar `try/catch`, limitar escopo e registrar ações.

```powershell
Get-WinEvent -LogName Security -MaxEvents 100 |
  Where-Object Id -in 4624,4625 |
  Select-Object TimeCreated, Id, ProviderName, Message
```

Isso é interpretação de eventos, não uma regra de detecção pronta. Execução remota, credenciais e políticas de execução devem seguir controles da organização.

## Automação segura

Antes de automatizar, defina objetivo, entrada, saída, idempotência, privilégio, rollback e observabilidade. Use contas de serviço com escopo mínimo, segredos em gerenciadores, logs sem dados sensíveis, timeouts e tratamento de falhas. Teste em dados não sensíveis e revise mudanças destrutivas.

| Risco | Mitigação |
|---|---|
| Injeção de shell | APIs estruturadas, validação e ausência de `eval` |
| Segredo em código | Secret manager e rotação |
| Dependência vulnerável | Inventário, lockfile e SCA |
| Falha parcial | Idempotência, transação e relatório |
| Log sensível | Redação e controle de acesso |

## Perguntas de revisão

<details><summary>Por que um hash em Python não substitui password hashing?</summary>Hashing rápido facilita tentativas offline; senhas exigem KDF deliberadamente custoso e salt único.</details>

<details><summary>Qual é a vantagem do pipeline do PowerShell?</summary>Ele preserva propriedades e tipos, reduzindo parsing frágil de texto.</details>

## Referências

- [Python Standard Library](https://docs.python.org/3/library/)
- [Python Secure Coding Guidelines](https://python.readthedocs.io/en/latest/library/security_warnings.html)
- [GNU Bash Manual](https://www.gnu.org/software/bash/manual/bash.html)
- [Microsoft Learn — PowerShell](https://learn.microsoft.com/en-us/powershell/)

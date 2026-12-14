# Matriz de cobertura

Esta matriz compara os requisitos da base com o estado após a reorganização. “Documentado” indica uma explicação estruturada no módulo; “parcial” indica que o assunto aparece, mas ainda precisa de aprofundamento ou referência específica.

| Prioridade | Requisito | Estado | Local |
|---|---|---|---|
| P0 | CIA, risco, controles, menor privilégio, Zero Trust | Documentado | [01](../01-security-fundamentals/README.md) |
| P0 | OSI, TCP/IP, DNS, HTTP(S), firewall, VPN | Documentado | [02](../02-computer-networking/README.md) |
| P0 | Terminal Linux, permissões, processos, systemd, logs, hardening | Documentado | [03](../03-linux/README.md) |
| P0 | Windows, NTFS, ACL, Event Logs, PowerShell | Documentado | [04](../04-windows-active-directory/README.md) |
| P0 | AD DS, DNS, Kerberos, NTLM, GPO e delegação | Documentado | [04](../04-windows-active-directory/README.md) |
| P0 | Python, Bash, PowerShell e automação segura | Documentado | [06](../06-programming-scripting/README.md) |
| P0 | Criptografia, hashing, senhas, HMAC, PKI e TLS | Documentado | [05](../05-cryptography/README.md) |
| P0 | Autenticação, autorização, MFA e sessões | Documentado | [07/authentication](../07-web-application-security/authentication/README.md), [12](../12-identity-access-management/README.md) |
| P0 | OWASP Top 10 vigente | Documentado | [07](../07-web-application-security/README.md) |
| P0 | CVE, CWE, CVSS, EPSS, KEV e priorização | Documentado | [09](../09-vulnerability-management/README.md) |
| P0 | IA aplicada à defesa e segurança de sistemas de IA | Documentado | [16](../16-artificial-intelligence/README.md) |
| P1 | REST, OAuth/OIDC, BOLA/BFLA e API Top 10 | Documentado | [08](../08-api-security/README.md) |
| P1 | Pentest, escopo, ROE, PTES e WSTG | Documentado | [10](../10-penetration-testing/README.md) |
| P1 | SOC, SIEM, SOAR, EDR, ATT&CK e IR | Documentado | [11](../11-defensive-security/README.md) |
| P1 | IAM, RBAC/ABAC, SSO, SAML e PAM | Documentado | [12](../12-identity-access-management/README.md) |
| P1 | SSDLC, SAST/DAST/SCA, SBOM e CI/CD | Documentado | [14](../14-devsecops-software-security/README.md) |
| P2 | Forense, cadeia de custódia, memória e timelines | Documentado | [13](../13-digital-forensics/README.md) |
| P2 | Cloud, responsabilidade compartilhada, CSPM e Kubernetes | Documentado | [15](../15-cloud-security/README.md) |
| P2 | GRC, LGPD, NIST CSF, ISO 27001/27002 e CIS Controls | Documentado | [17](../17-governance-risk-compliance/README.md) |

## Pendências de aprofundamento

- Atualizar periodicamente páginas que dependem de classificações versionadas.
- Adicionar referências específicas a cada subseção quando uma página crescer.
- Revisar exemplos com ferramentas conforme versões locais, sem transformar o repositório em laboratório.
- Criar traduções somente quando houver manutenção sustentável; o idioma principal continua português.

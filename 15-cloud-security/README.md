# 15 — Cloud Security

## Model e responsabilidade

IaaS fornece infraestrutura, PaaS plataforma e SaaS aplicação pronta. O provedor protege partes da infraestrutura; o cliente continua responsável por dados, identidades e configurações conforme o serviço. O modelo de responsabilidade compartilhada é contrato e arquitetura, não desculpa para omissão.

## Controles essenciais

IAM cloud deve usar papéis, MFA, sessões curtas, segregação e logs. Redes virtuais, security groups, rotas e endpoints privados definem exposição. Armazenamento precisa de políticas mínimas, bloqueio de acesso público, versionamento e criptografia em repouso. Segredos devem ficar em serviços de gestão, não em imagens ou repositórios.

Logging centralizado, detecção de configuração inadequada e CSPM ajudam a encontrar drift. Criptografia em trânsito depende de TLS; em repouso depende de chaves e política de acesso. Kubernetes adiciona API server, RBAC, namespaces, admission, imagens e secrets; um cluster não é seguro somente por estar “na nuvem”.

## Referências

- [NIST SP 800-144 — Cloud Computing](https://csrc.nist.gov/pubs/sp/800/144/final)
- [CISA Cloud Security](https://www.cisa.gov/topics/cloud-security)
- [Kubernetes Security](https://kubernetes.io/docs/concepts/security/)
- [CNCF Cloud Native Security Whitepaper](https://github.com/cncf/sig-security/blob/main/security-whitepaper/CNCF_cloud-native-security-whitepaper-May2022.pdf)

# 03 — Linux

## Arquitetura e sistema de arquivos

O kernel gerencia processos, memória, dispositivos e rede; o shell interpreta comandos; utilitários e serviços usam interfaces do sistema. `/etc` concentra configuração, `/var/log` dados variáveis e logs, `/home` dados de usuários, `/proc` e `/sys` visões do kernel e `/tmp` arquivos temporários. O caminho absoluto começa em `/`; o relativo depende do diretório atual.

## Terminal e composição de comandos

`pwd`, `ls`, `cd`, `cp`, `mv`, `mkdir`, `rm`, `find`, `less` e `man` formam o vocabulário inicial. Redirecionamento (`>`, `>>`, `<`) envia fluxos; pipe (`|`) conecta a saída de um processo à entrada de outro. A expansão de shell ocorre antes da execução, então aspas, globbing e validação são parte da segurança.

```bash
journalctl -u ssh --since today | grep -i "failed"
```

O exemplo consulta logs e filtra texto; não substitui correlação, retenção, fuso horário ou controle de acesso aos registros.

## Identidade, permissões e privilégios

Usuários têm UID, grupos têm GID e processos carregam credenciais. Em `rwx`, leitura vale 4, escrita 2 e execução 1; `chmod 640 arquivo` dá `rw-` ao proprietário, `r--` ao grupo e nada aos demais. `chown` altera proprietário; `umask` remove bits padrão na criação.

SUID executa um arquivo com o UID do proprietário; SGID pode usar o grupo do arquivo ou herdar grupo em diretórios; sticky bit em diretório compartilhado restringe remoção ao dono do arquivo, dono do diretório ou root. `sudo` delega comandos conforme política, com auditoria e privilégio mínimo. Não confundir “root pode fazer” com “root deve fazer”.

## Processos, serviços e tarefas

PID identifica processos; sinais solicitam ações (`TERM` permite encerramento limpo, `KILL` é último recurso). `systemd` inicializa e supervisiona unidades; revisar `systemctl status`, dependências, usuário do serviço e diretórios graváveis ajuda no hardening. `cron` e timers agendam tarefas: segredos em scripts e caminhos relativos ampliam risco.

Gerenciadores de pacotes verificam versões e assinaturas conforme a distribuição. Atualização segura exige repositórios confiáveis, inventário, teste e janela de mudança.

## Rede, SSH e logs

Ferramentas como `ip`, `ss`, `resolvectl` e `hostnamectl` mostram configuração e sockets. SSH deve usar chaves protegidas, usuários restritos, MFA ou bastion quando aplicável, e desabilitar métodos desnecessários. Logs podem chegar por syslog ou `journald`; autenticação costuma ser registrada em arquivos de `auth`/`secure` e eventos de sistema em journal. Retenção, sincronização de relógio, permissão e encaminhamento centralizado determinam valor forense.

## Hardening e auditoria

Um baseline defensivo remove pacotes e serviços não usados, aplica atualizações, restringe interfaces, usa firewall local, separa contas administrativas, protege backups e monitora alterações. AppArmor restringe programas por perfis; SELinux aplica políticas baseadas em contexto e rótulos. Ambos reduzem impacto, mas exigem política testada e observabilidade.

Auditoria compara configuração observada a um baseline documentado, registra exceções e valida mudanças. “Seguro” é uma conclusão contextual, não um estado permanente.

## Perguntas de revisão

<details><summary>Por que permissões octais não são suficientes para auditoria?</summary>Porque ACLs, atributos especiais, contexto MAC, grupos efetivos e permissões do diretório pai também alteram o acesso.</details>

<details><summary>Qual é o papel do journald?</summary>Coletar e consultar eventos estruturados do sistema; retenção, exportação e proteção continuam sendo decisões administrativas.</details>

## Referências

- [Linux man-pages](https://man7.org/linux/man-pages/)
- [systemd Documentation](https://www.freedesktop.org/wiki/Software/systemd/)
- [GNU Bash Reference](https://www.gnu.org/software/bash/manual/)
- [Ubuntu Server Guide — Security](https://ubuntu.com/server/docs/security)
- [SELinux Project](https://selinuxproject.org/page/Main_Page)

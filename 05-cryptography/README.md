# 05 — Cryptography

## Objetivos

Relacionar uma finalidade de segurança ao mecanismo correto, distinguir encoding, hashing, criptografia e assinatura, e explicar como chaves, certificados e TLS formam uma cadeia de confiança.

## Mecanismos e finalidades

| Mecanismo | Objetivo | Exemplo | Não resolve sozinho |
|---|---|---|---|
| Encoding | Representação reversível | Base64URL | Confidencialidade |
| Hash | Resumo e comparação de integridade | SHA-256 | Prova de segredo ou origem |
| Criptografia simétrica | Confidencialidade com segredo compartilhado | AES-GCM | Distribuição inicial da chave |
| Criptografia assimétrica | Confidencialidade ou assinatura com par de chaves | RSA, ECC | Gestão de identidade por si só |
| HMAC | Integridade e autenticidade com segredo | HMAC-SHA-256 | Não repúdio público |
| Assinatura digital | Integridade e origem vinculada à chave privada | RSA-PSS, ECDSA | Confidencialidade |

AES é eficiente para dados; RSA e ECC são usados em operações de chave/assinatura e exigem parâmetros seguros. Não se deve inventar um protocolo combinando primitives sem análise; bibliotecas maduras e modos autenticados, como AES-GCM, evitam separar confidencialidade de integridade.

## Senhas, salt e KDF

Senha é um segredo de baixa entropia e deve ser armazenada com password hashing deliberadamente custoso. Salt único impede que duas senhas iguais produzam o mesmo resultado e frustra tabelas pré-computadas. Argon2id, scrypt, bcrypt e PBKDF2 são opções conforme plataforma e política; SHA-256 isolado é rápido demais. Um pepper pode adicionar segredo fora do banco, mas não substitui salt e KDF.

## HMAC, troca de chaves e PKI

HMAC usa segredo compartilhado e autentica mensagens entre participantes que confiam uns nos outros. Troca de chaves (por exemplo, Diffie–Hellman/ECDH) estabelece material compartilhado sem enviar o segredo em claro; autenticação do peer ainda é necessária para impedir MITM.

PKI liga identidade a chave pública por certificados assinados por autoridades certificadoras. O cliente valida cadeia, nome, validade, uso da chave e revogação conforme política. Um certificado válido para o nome errado não autentica o servidor desejado.

## TLS e gestão do ciclo de vida

TLS negocia versão e algoritmos, autentica servidores e estabelece chaves de sessão. HTTPS protege dados em trânsito entre pontos que realmente participam do TLS; proxies e endpoints intermediários mudam essa fronteira. Gestão de chaves inclui geração, armazenamento, rotação, backup, revogação, destruição e separação por ambiente.

```mermaid
sequenceDiagram
  participant C as Cliente
  participant S as Servidor
  C->>S: ClientHello e parâmetros
  S-->>C: ServerHello + certificado + prova da chave
  C->>S: valida cadeia e deriva segredo de sessão
  C<->>S: dados protegidos e autenticados
```

## Algoritmos obsoletos e limitações

MD5 e SHA-1 não devem ser escolhidos para novas garantias de colisão; DES/3DES, RC4 e SSLv3 são legados. Criptografia não corrige chaves expostas, autorização ausente, endpoints comprometidos, metadados observáveis ou uso incorreto de nonce. A segurança depende do algoritmo, implementação, configuração e ciclo de vida.

## Perguntas de revisão

<details><summary>Hashing é criptografia?</summary>Não. Hash produz resumo sem reversão esperada; criptografia é projetada para reversão por quem tem a chave.</details>

<details><summary>Por que HMAC não oferece não repúdio?</summary>Todos os participantes conhecem o mesmo segredo, então qualquer um deles poderia ter produzido o MAC.</details>

## Referências

- [NIST FIPS 197 — AES](https://csrc.nist.gov/pubs/fips/197/final)
- [NIST SP 800-57 — Key Management](https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final)
- [RFC 8446 — TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446)
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)

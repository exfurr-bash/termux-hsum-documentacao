# 06 — Referências e rastreabilidade

## Fonte primária dos resultados

Sessão de testes do usuário em 14/12/2026, incluindo comandos ADB, saídas do shell, resultados de montagem, hash do bootstrap, logs de postinst, diagnóstico de rede, fotografia da interface com erro e instalação de `hello`. Os resultados são relatos observados pelo usuário, não medições independentes do autor da documentação.

## Referências públicas

Consultadas em 14/12/2026 para contextualizar o experimento. A documentação não reproduz o código-fonte integral de terceiros.

1. **Termux: issue #5361 — inicialização no Googlebook.** Relata a diferença de usuário inicial e aponta para a verificação de usuário no código. https://github.com/termux/termux-app/issues/5361
2. **Termux: issue #5369 — ambiente de terminal em Googlebook.** Discussão relacionada a dispositivos HSUM. https://github.com/termux/termux-app/issues/5369
3. **Termux: instalador do bootstrap (árvore master).** Referência para o mecanismo geral de instalação; master pode diferir da versão testada. https://github.com/termux/termux-app/blob/master/app/src/main/java/com/termux/app/TermuxInstaller.java
4. **Termux: releases.** Contexto das versões e variantes de APK. https://github.com/termux/termux-app/releases
5. **Termux packages: documentação de mantenedores.** Contexto do bootstrap embarcado e do prefixo. https://github.com/termux/termux-packages/wiki/For-maintainers#bootstraps
6. **AOSP: suporte a múltiplos usuários.** Conceito de headless system user e separação de dados. https://source.android.com/docs/devices/admin/multi-user
7. **AOSP: NetworkPolicyManagerService, revisão 1501a37.** Referência para razões de bloqueio e exceções associadas a estado do UID; não implica que a ROM testada use essa revisão exata. https://android.googlesource.com/platform/frameworks/base/+/1501a37f2b94ebfef12104c3214555758976ed61/services/core/java/com/android/server/net/NetworkPolicyManagerService.java

## Observações editoriais

- O SHA-256 e a contagem de entradas foram registrados na sessão; não foi baixado novamente um bootstrap externo para comparação independente durante a elaboração do ZIP.
- Os comandos de reprodução derivam dos comandos usados no experimento, com verificações explícitas adicionadas em alguns pontos. Essas alterações editoriais são indicadas no guia.
- Não incluímos APK, bootstrap, binários, códigos ADB, fotografia original ou logs completos de rede. Isso mantém o pacote pequeno e evita redistribuição desnecessária de dados.
- A retomada após reboot e propostas para a interface são inferências e planos, não resultados já testados.

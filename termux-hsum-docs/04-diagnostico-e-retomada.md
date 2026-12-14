# 04 — Diagnóstico, retomada e encerramento

## Diagnóstico por sintomas

| Sintoma | Interpretação / ação |
|---|---|
| `ADB Root access is disabled by system setting` | A configuração de desenvolvimento não autoriza ADB root. Use somente o acesso administrativo previsto no dispositivo. |
| `mount: bad /etc/fstab` | Sintaxe do mount incompatível com o Toybox observado. Veja o procedimento isolado do guia. |
| Campos `shared:` após unshare | Namespace novo não garante propagação isolada; interrompa antes do tmpfs. |
| Inodes diferentes | Bind mount não comprovado. Não instale. |
| `package not debuggable` | `run-as` não está disponível para a build; não contorne a proteção. |
| ZIP ilegível ou hash divergente | Confira APK, arquitetura, versão, extração e transferência. Não instale arquivos não verificados. |
| `usr` ou `usr-staging` já existe | Preserve dados e investigue instalação anterior ou parcial. |
| Second stage já iniciada | Verifique o log anterior. Não remova lock nem repita automaticamente. |
| `Could not resolve host` | Pode ser DNS, mas também política de conectividade. Compare as evidências abaixo. |
| `APP_BACKGROUND` efetivo | O sistema está restringindo a conectividade do UID em seu estado atual. |
| Erro de usuário primário na interface | Limitação do APK, independente da existência de Bash via ADB. |

## Diagnóstico de rede (somente leitura)

Dentro do Bash experimental:

```bash
curl -I --connect-timeout 8 https://1.1.1.1
curl -I --connect-timeout 8 https://packages-cf.termux.dev
ls -lZ /dev/socket/dnsproxyd /dev/socket/fwmarkd
id
cat /proc/self/status | grep -E 'Uid|Gid|Groups|CapEff'
readlink /proc/self/ns/net
```

No controlador, em outra sessão:

```sh
adb shell 'ping -c 2 -W 3 1.1.1.1'
adb shell 'ping -c 2 -W 3 packages-cf.termux.dev'
adb shell 'run-as com.termux --user 10 /system/bin/ping -c 2 -W 3 1.1.1.1'
adb shell 'dumpsys netpolicy | grep "UID=1010011 "'
adb shell 'cmd activity get-uid-state 1010011'
adb shell 'dumpsys package com.termux | grep -iE "INTERNET|ACCESS_NETWORK_STATE|stopped=|suspended="'
adb shell 'readlink /proc/self/ns/net'
```

Ping e HTTPS são protocolos distintos. Ping bem-sucedido como root não prova que um aplicativo pode acessar HTTPS. Um `apt update` que exibe avisos de download pode manter índices antigos mesmo exibindo mensagem de pacotes atualizados.

Observe o estado do UID antes e após a abertura normal da Activity pelo usuário, sem modificar restrições do sistema. Se o estado efetivo não for NONE, não presuma que a rede esteja disponível. A solução de produção deve usar o ciclo de vida e as APIs normais do Android, respeitando as políticas vigentes.

## Retomar uma sessão existente

Se o shell original que sustenta o namespace ainda estiver aberto, volte a ele; não presuma que uma nova sessão ADB veja as mesmas montagens. O namespace se mantém enquanto referenciado por processos ou outros descritores.

Se já tiver sido encerrado ou se o notebook reiniciou, os dados reais do bootstrap podem permanecer em `/data/user/10/com.termux/files/usr`. Verifique a existência e identidade do pacote e o conteúdo de `files` primeiro. Recrie apenas o namespace e o bind conforme as etapas 1–2 do guia, depois use a identidade do próprio aplicativo e as variáveis da etapa 5. Não extraia o bootstrap novamente sobre uma instalação existente e não repita a second stage.

Esse fluxo de retomada é uma inferência a partir da semântica de namespaces e do bind mount; não foi validado após reinicialização durante o experimento.

## Encerramento e proteção de dados

Saia do Bash, do shell `run-as` e do shell `unshare` de forma ordenada. Quando o último processo ou referência ao namespace desaparecer, os mounts temporários serão liberados; não é necessário desmontar o `/data/data` do sistema. O encerramento não desfaz os arquivos gravados no diretório real do usuário 10.

Não desinstale nem limpe os dados do APK para tentar corrigir o erro de interface: isso pode excluir o bootstrap e o HOME. Faça backup por meios apropriados ao dispositivo antes de alterações no APK. Ao terminar, desligue a depuração ADB root e sem fio pelas configurações autorizadas, se não forem mais necessárias. Remova o ZIP temporário do alvo apenas após confirmar que não será usado em outro teste; não o confunda com o diretório instalado.

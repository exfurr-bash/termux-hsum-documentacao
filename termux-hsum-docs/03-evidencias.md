# 03 — Evidências e resultados

Data do experimento: 14/12/2026. Excertos transcritos dos logs enviados pelo usuário; linhas não essenciais e identificadores de rede foram omitidos. Não são logs coletados de forma independente pelo autor desta documentação.

## A. Ambiente

```text
Users:
  UserInfo{0:Usuário do sistema:811} running
  UserInfo{10:Proprietário:4412} running
ro.fw.mu.headless_system_user = true
SELinux: Permissive
package:com.termux uid:1010011
primaryCpuAbi=x86_64
versionCode=1002 minSdk=24 targetSdk=28
versionName=0.118.3
```

O caminho `/data/data/com.termux` não existia antes do teste. `/data/user/10/com.termux/files` continha somente as entradas `.` e `..`.

## B. Namespaces e bind mount

```text
mnt:[4026533166]  # experimental
mnt:[4026532417]  # original
mount: bad /etc/fstab: No such file or directory
```

O erro se referia à tentativa inicial de ajustar a propagação com sintaxe do util-linux. Depois de `rslave`, não foram encontrados mounts com `shared:`.

```text
66306:272726 1010011:1010011 /data/data/com.termux
66306:272726 1010011:1010011 /data/user/10/com.termux
```

A entrada do mountinfo do bind indicava ext4 e `master:2`; a do tmpfs indicava `mode=771,uid=1000,gid=1000`.

```text
uid=1010011(u10_a11) gid=1010011(u10_a11)
context=u:r:runas_app:s0:c11,c256,c522,c768
WRITABLE
mnt:[4026533166]
```

## C. Bootstrap e terminal

```text
Arquivos: 3491
Bootstrap extraído com sucesso!
1c124ec2396ee70a51b0b0a574f29aa659526aa2b9f558f993b2fb05d1e51855
[1/4] Extraindo bootstrap...
[2/4] Configurando permissoes...
[3/4] Criando links simbolicos...
[4/4] Finalizando instalacao...
BOOTSTRAP INSTALADO!
5.2.37(1)-release
x86_64
/data/data/com.termux/files/usr/bin/bash
apt 2.8.1 (x86_64)
u10_a11
```

`dpkg --audit` não produziu alertas; `apt-get check` não exibiu erros de dependências. A criação e exclusão do arquivo de teste funcionaram. Inicialmente o arquivo tinha modo 0666, motivando a adoção de `umask 077` nas sessões posteriores. Isso não muda retroativamente outros arquivos.

## D. Segunda etapa

```text
[*] Running 'nano' package postinst
[*] Running 'termux-exec' package postinst
termux-exec.postinst: android_build_version_sdk: '37'
termux-exec: system_linker_exec_mode: 'enable'
termux-exec: app_data_file_exec_exempted: 'false'
termux-exec: system_linker_exec_enabled: 'true'
[*] The termux bootstrap second stage completed successfully
Exit code: 0
```

O postinst escolheu `libtermux-exec-linker-ld-preload.so` como biblioteca principal via `libtermux-exec-ld-preload.so`.

## E. Rede antes e depois

| Indicador | Antes | Com a Activity original em primeiro plano |
|---|---|---|
| UID no ActivityManager | 20 (NONEXISTENT) | 2 (TOP) |
| Motivo efetivo | APP_BACKGROUND | NONE |
| Resolução de domínio | Falha | Sucesso |
| HTTPS ao repositório | Falha | HTTP/2 200 |
| APT | Índices não atualizados | 619 kB baixados em 2 s |

Ambos os shells apresentavam `net:[4026531833]`. A permissão INTERNET estava concedida. O ping como UID do Termux falhava com `sendmsg: Operation not permitted`; o ping por ADB root funcionava. A tentativa pela configuração convencional de bateria não alterou o estado registrado.

O erro da interface original na fotografia indicava que o bootstrap não era aceito fora do usuário primário e que o prefixo era fixo. A fotografia não foi incluída no ZIP; o texto foi resumido.

## F. Pacote externo — resultado final

```text
The following NEW packages will be installed:
  hello
0 upgraded, 1 newly installed, 0 to remove and 75 not upgraded.
Need to get 32.0 kB of archives.
After this operation, 152 kB of additional disk space will be used.
Selecting previously unselected package hello.
(Reading database ... 4473 files and directories currently installed.)
Unpacking hello (2.12.3-1) ...
Setting up hello (2.12.3-1) ...
Hello, world!
```

Esse resultado é a evidência mais forte do ciclo completo: resolução de nome, conexão, obtenção de pacote, instalação e execução nativa, sem recompilar o pacote `hello`.

## G. Matriz de validação

| Teste | Status |
|---|---|
| Bind mount isolado e identidade de inode | Confirmado |
| UID e contexto de arquivo preservados | Confirmado |
| Bootstrap íntegro segundo ZIP e hash registrado | Confirmado |
| Bash nativo x86_64 | Confirmado |
| DPKG, APT e escrita no HOME | Confirmado |
| Segunda etapa do bootstrap | Confirmado |
| DNS, HTTPS e índices com Activity visível | Confirmado |
| Instalação e execução de pacote externo | Confirmado |
| Conectividade independente do ciclo da Activity | Não demonstrado |
| Interface gráfica funcional | Não resolvido |
| Persistência automática após reboot | Não testada |
| SELinux enforcing | Não testado |
| Equivalência ao sandbox de produção | Não demonstrada |

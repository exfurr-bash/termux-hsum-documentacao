# 02 — Guia de reprodução

> Procedimento experimental para a mesma classe de dispositivo próprio. Não é uma instalação suportada. Faça backup e confirme a identidade e a arquitetura em seu dispositivo. Não presuma que UID, usuário, hash ou versão coincidam em outra instalação. O guia é reconstruído de testes do usuário; as guardas adicionais não foram testadas no hardware.

## 0. Pré-requisitos e sessões

- APK Termux 0.118.3 para x86_64 instalado no usuário 10, com `run-as` disponível para este pacote (APK depurável).
- ADB autorizado, `adb root` disponível por configuração de desenvolvimento do dispositivo.
- Cliente ADB e Python 3 no equipamento de controle (no teste: celular com Termux).
- Toybox com `unshare`, `mount`, `unzip` no Android alvo.
- Diretório de dados do Termux existente, desbloqueado e sem instalação prévia para as etapas de bootstrap.
- SELinux permissivo era uma condição do teste, não uma instrução de configuração. Em enforcing, a compatibilidade é desconhecida.

Mantenha duas sessões: A (ADB interativo, preserva o namespace) e B (terminal do controlador, para comandos ADB independentes). Não compartilhe o código de pareamento nem exponha ADB a redes não confiáveis.

## 1. Sessão A — identificar o ambiente

Conecte pelo ADB usando o pareamento autorizado exibido pelo próprio Android. Em depuração sem fio, as portas de pareamento e conexão podem diferir.

```sh
adb devices
adb root
adb shell
```

No alvo:

```sh
am get-current-user
pm list users
getprop ro.fw.mu.headless_system_user
getenforce
id
cmd package list packages -U --user 10 com.termux
ls -ldnZ /data/data /data/user/0 /data/user/10 \
  /data/data/com.termux /data/user/10/com.termux \
  /data/user/10/com.termux/files
command -v unshare
```

O caminho legado ausente é esperado na configuração testada. Se houver dados preexistentes, não os substitua nem prossiga automaticamente.

## 2. Sessão A — namespace e bind mount

```sh
unshare -m /system/bin/sh
readlink /proc/$$/ns/mnt
readlink /proc/$PPID/ns/mnt
grep ' shared:' /proc/self/mountinfo
```

Compare os identificadores. Se forem iguais ou se `unshare` falhar, interrompa. No Toybox utilizado, `mount --make-rprivate /` falhou com uma mensagem sobre fstab. A forma abaixo funcionou no aparelho:

```sh
mount -o rslave -t tmpfs none /
grep ' shared:' /proc/self/mountinfo
```

Só prossiga se o mount anterior retornar sucesso, `mountinfo` estiver legível e o grep não encontrar campos `shared:` (código 1, não um erro de leitura). Se a propagação não estiver isolada, saia desse shell e investigue. Não monte o tmpfs em `/data/data` no namespace do sistema.

```sh
mount -t tmpfs -o mode=0771,uid=1000,gid=1000 tmpfs /data/data &&
mkdir /data/data/com.termux &&
mount -o bind /data/user/10/com.termux /data/data/com.termux
```

Verifique:

```sh
stat -c '%d:%i %u:%g %n' \
  /data/data/com.termux /data/user/10/com.termux
ls -ldnZ /data/data/com.termux
ls -laZ /data/data/com.termux/files
grep '/data/data' /proc/self/mountinfo
```

Os números de dispositivo e inode devem coincidir. No teste: `66306:272726`, com `1010011:1010011`. Se não coincidirem, não instale nada. O diretório `files` estava vazio inicialmente.

Valide a identidade não-root antes da instalação:

```sh
run-as com.termux --user 10 /system/bin/sh -c '
  id
  pwd
  ls -ld /data/data/com.termux/files
  test -w /data/data/com.termux/files && echo WRITABLE
  readlink /proc/self/ns/mnt
'
```

A saída deve mostrar o UID do próprio aplicativo e o namespace experimental. Se `run-as` negar acesso por APK não depurável, não tente contornar a proteção; use uma build de desenvolvimento autorizada e compatível em ambiente de testes.

## 3. Sessão B — extrair o bootstrap original

Inspecione o APK e a arquitetura:

```sh
adb shell getprop ro.product.cpu.abilist
adb shell pm path --user 10 com.termux
adb shell 'dumpsys package com.termux | grep -E "versionName=|versionCode=|primaryCpuAbi="'
```

No controlador, extraia a biblioteca do APK já instalado:

```sh
adb exec-out 'unzip -p "$(pm path --user 10 com.termux | head -n 1 | cut -d: -f2-)" lib/x86_64/libtermux-bootstrap.so' > bootstrap.so
```

No Python do controlador, salve ou execute o seguinte código (o formato pressupõe o ZIP embutido observado, sem ZIP64):

```python
import struct
import zipfile
import io
from pathlib import Path

data = Path('bootstrap.so').read_bytes()
end = data.rfind(b'PK\x05\x06')
assert end >= 0, 'ZIP não encontrado'
size, offset = struct.unpack_from('<II', data, end + 12)
comment = struct.unpack_from('<H', data, end + 20)[0]
start = end - size - offset
assert start >= 0
archive = data[start:end + 22 + comment]
with zipfile.ZipFile(io.BytesIO(archive)) as z:
    assert z.testzip() is None
    assert 'SYMLINKS.txt' in z.namelist()
    print('Arquivos:', len(z.namelist()))
Path('bootstrap-x86_64.zip').write_bytes(archive)
```

```sh
sha256sum bootstrap-x86_64.zip
```

Resultado exato observado para essa variante:

```text
1c124ec2396ee70a51b0b0a574f29aa659526aa2b9f558f993b2fb05d1e51855
```

Foram registrados 3491 itens e 29472482 bytes. O hash não é universal; se divergir, confira a versão e procedência antes de extrair. Não execute o hash como um comando.

```sh
adb push bootstrap-x86_64.zip /data/local/tmp/
adb shell chmod 644 /data/local/tmp/bootstrap-x86_64.zip
```

## 4. Sessão A — instalar como UID do aplicativo

No shell experimental (não em uma nova conexão ADB):

```sh
run-as com.termux --user 10 /system/bin/sh
id
readlink /proc/self/ns/mnt
```

Confira o UID 1010011 e o namespace de teste. O bloco abaixo corresponde à instalação que funcionou no experimento. Não execute sobre um `usr` existente. Se ocorrer falha, preserve o staging para diagnóstico; não o apague automaticamente.

```sh
(
    set -e
    umask 077
    export PREFIX=/data/data/com.termux/files/usr
    export HOME=/data/data/com.termux/files/home
    ZIP=/data/local/tmp/bootstrap-x86_64.zip
    STAGING="${PREFIX}-staging"

    test "$(id -u)" = 1010011
    test -r "$ZIP"
    test ! -e "$PREFIX"
    test ! -e "$STAGING"

    mkdir "$STAGING"
    cd "$STAGING"
    echo '[1/4] Extraindo bootstrap...'
    /system/bin/unzip -q "$ZIP"

    echo '[2/4] Configurando permissoes...'
    for dir in bin libexec lib/apt/methods; do
        if [ -d "$dir" ]; then
            find "$dir" -type f -exec chmod 700 {} \;
        fi
    done
    if [ -f lib/apt/apt-helper ]; then
        chmod 700 lib/apt/apt-helper
    fi

    echo '[3/4] Criando links simbolicos...'
    while IFS= read -r line || [ -n "$line" ]; do
        [ -n "$line" ] || continue
        target="${line%%←*}"
        link="${line#*←}"
        test "$target" != "$line"
        mkdir -p "$(dirname "$link")"
        ln -s "$target" "$link"
    done < SYMLINKS.txt
    rm SYMLINKS.txt

    echo '[4/4] Finalizando instalacao...'
    cd ..
    mv "$STAGING" "$PREFIX"
    mkdir -p "$HOME" "$PREFIX/tmp"
    echo 'BOOTSTRAP INSTALADO!'
)
```

A restauração das permissões reproduz o procedimento observado; não é uma garantia de equivalência bit a bit com o instalador oficial. Use somente o bootstrap confiável e verificado da versão correspondente.

## 5. Sessão A — iniciar o Bash nativo

```sh
export PREFIX=/data/data/com.termux/files/usr
export HOME=/data/data/com.termux/files/home
export TMPDIR="$PREFIX/tmp"
export PATH="$PREFIX/bin:/system/bin"
export TERM=xterm-256color
umask 077
cd "$HOME"
"$PREFIX/bin/bash" --noprofile --norc
```

Dentro do Bash:

```bash
echo "$BASH_VERSION"
id
uname -m
which bash
apt --version
dpkg --audit
apt-get check
dpkg-query -W | head -n 15
```

Teste de escrita com nome novo e exclusivo (variação mais cautelosa do `touch` original):

```bash
testfile=$(mktemp "$HOME/.termux-test.XXXXXX") &&
ls -l "$testfile" && rm -- "$testfile"
```

## 6. Sessão A — segunda etapa oficial do bootstrap

O script existente executa os `postinst` e mantém um lock para impedir repetição. Não rode como root. Não remova o lock em caso de falha.

```bash
export TERMUX__UID="$(id -u)"
export TERMUX__USER_ID=10
export TERMUX_VERSION=0.118.3
export TERMUX_APP_PID=""
umask 077
STAGE="$PREFIX/etc/termux/bootstrap/termux-bootstrap-second-stage.sh"
if [ ! -f "$STAGE" ]; then
    echo 'Script second stage ausente; verificar a variante'
elif [ -e "$STAGE.lock" ] || [ -L "$STAGE.lock" ]; then
    echo 'Second stage ja iniciada; nao repetir automaticamente'
else
    bash "$STAGE"
    echo "Exit code: $?"
fi
```

Resultado observado: `nano` e `termux-exec` configurados, com `Exit code: 0`. A biblioteca LD_PRELOAD foi selecionada pelo postinst; não se confirmou que ela estava carregada em toda sessão posterior.

## 7. Rede — verificação e comportamento observado

Em A, `apt update` inicialmente falhou por resolução de nomes. Conexão HTTPS por IP também falhou. Em B, o ADB root conseguia resolver os domínios. Os diagnósticos indicaram `APP_BACKGROUND` e UID `NONEXISTENT` no ActivityManager. Consulte [04-diagnostico-e-retomada.md](04-diagnostico-e-retomada.md) para os comandos de leitura.

Durante o experimento, a abertura normal da Activity original no usuário 10 (mantida visível, mesmo com o erro de bootstrap) foi acompanhada por `TOP` e `effective=NONE`. Isso demonstrou a relação entre o ciclo de vida do aplicativo e sua conectividade, sem alterar políticas do Android. Não se trata de uma garantia de conectividade em segundo plano.

## 8. Teste final

Com o aplicativo normalmente em primeiro plano e o estado de rede permitido pelo sistema, no Bash experimental:

```bash
curl -I --connect-timeout 8 https://packages-cf.termux.dev
apt update
apt install hello && hello
```

Resultado registrado: índices atualizados, 75 pacotes atualizáveis e instalação de `hello` x86_64 versão `2.12.3-1` (32 kB).

```text
Hello, world!
```

Não foi realizado `apt upgrade` geral, para manter o estado experimental de referência. A interface gráfica original não foi reparada.

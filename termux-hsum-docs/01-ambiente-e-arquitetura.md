# 01 — Ambiente, hipótese e arquitetura

## 1. Ambiente observado

| Item | Valor |
|---|---|
| Hardware | Notebook Samsung Galaxy Book 4 (modelo informado anteriormente pelo usuário) |
| Sistema | CapivaOS, baseado em Android para computadores, segundo o usuário |
| Android | 17, SDK 37 (confirmado pelo log do termux-exec) |
| Arquitetura do pacote | x86_64 |
| ABIs anunciadas | x86_64, x86, arm64-v8a, armeabi-v7a, armeabi |
| Usuário Android ativo | 10 (Proprietário) |
| Usuário 0 | Usuário do sistema, em execução |
| HSUM | `ro.fw.mu.headless_system_user=true` |
| SELinux | Permissive, já existente no ambiente |
| Termux | 0.118.3, versionCode 1002, targetSdk 28, minSdk 24 |
| UID / GID do Termux | 1010011 / 1010011 (`u10_a11`) |
| Sistema de arquivos dos dados | ext4, conforme mountinfo |
| Acesso administrativo | ADB root autorizado nas opções de desenvolvedor |

A atribuição do CapivaOS a uma base específica da Google foi informada pelo usuário; não foi validada a árvore de fontes da ROM, nem registrado o build fingerprint.

## 2. Hipótese

Os pacotes do Termux têm caminhos absolutos de instalação, incluindo o prefixo `/data/data/com.termux/files/usr`. Em HSUM, os dados do proprietário estão em `/data/user/10/com.termux`. A hipótese foi que a incompatibilidade não exigiria recompilar todos os pacotes: bastaria fornecer o caminho esperado ao ambiente de teste e executar o bootstrap com a identidade do aplicativo.

A mensagem da interface indica uma verificação de usuário primário além da exigência de caminho. A hipótese não pressupõe que a interface original seja reparada pelo bind mount.

## 3. Identidade Android

A relação usada no experimento é `UID = userId × 100000 + appId`. Neste caso, `10 × 100000 + 10011 = 1010011`. O UID foi atribuído pelo PackageManager; nenhum usuário Linux adicional foi criado.

- Diretório original: `/data/user/10/com.termux`.
- Caminho legado esperado: `/data/data/com.termux`.
- Contexto de arquivo: `u:object_r:app_data_file:s0:c11,c256,c522,c768`.
- Contexto do processo experimental: `u:r:runas_app:s0:c11,c256,c522,c768`.

O contexto do processo não equivale ao de uma Activity normal. Grupos suplementares herdados do ADB também apareceram na sessão. `CapEff` era zero, mas não se demonstrou equivalência completa ao sandbox de um aplicativo lançado pelo Android.

## 4. Mapeamento de montagem

```text
Namespace experimental (4026533166)
  /data/data                 tmpfs, modo 0771, UID/GID 1000
    /com.termux              bind mount ────────────┐
      /files/usr             prefixo Termux         │
      /files/home            HOME                   │
                                                    ▼
Dados reais: /data/user/10/com.termux (ext4)

Namespace original (4026532417)
  /data/data                 visão original dos dados do usuário 0
```

`unshare -m` criou outro namespace de montagem, mas inicialmente os mounts continuavam compartilhados. `rslave` removeu a propagação de eventos locais de volta aos mounts superiores; eventos externos ainda podem chegar ao namespace de teste. A ausência de campos `shared:` em mountinfo foi conferida antes do tmpfs.

O tmpfs mascara a visão de `/data/data` somente no namespace experimental. O bind mount aponta para o mesmo inode da origem: não copia dados, e alterações feitas nos arquivos reais persistem mesmo que o namespace desapareça.

## 5. Rede

O shell experimental compartilhou o namespace de rede do ADB normal (`4026531833`). O UID tinha INTERNET concedida e pertencia ao grupo inet, mas o sistema registrava `APP_BACKGROUND` como bloqueio efetivo. O ActivityManager inicialmente classificava o UID como NONEXISTENT, pois o shell foi iniciado fora do ciclo normal de Activities.

Quando a Activity do Termux foi aberta normalmente e permaneceu visível com sua mensagem de erro, o sistema classificou o UID como TOP e o bloqueio efetivo passou a NONE. A conexão HTTPS e a atualização dos índices APT funcionaram em seguida. Não foram alteradas regras de rede, eBPF, netd ou SELinux.

A interface, por sua vez, continuou sem conseguir criar uma sessão de terminal. São dois processos com o mesmo UID, mas sem garantia de compartilharem o mesmo namespace de montagem.

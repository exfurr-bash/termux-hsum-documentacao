# Termux no Android com Headless System User Mode (HSUM)

**Prova de conceito: CapivaOS / Android 17, x86_64, usuário 10**  
Experimento realizado em 14 de dezembro de 2026 • Documentação v1.0 • PT-BR

## Resumo

O Termux 0.118.3 recusava a inicialização do bootstrap no notebook por não estar no usuário Android 0. O experimento demonstrou que os binários oficiais x86_64 podem ser executados com o UID real do aplicativo no usuário 10, usando um bind mount em um namespace de montagem separado. A instalação manual do bootstrap e sua segunda etapa foram concluídas. A conectividade voltou quando a Activity original foi colocada em primeiro plano, apesar do erro na interface. O teste final instalou e executou o pacote `hello` via APT.

**Resultado:** ambiente de linha de comando funcional via ADB; interface gráfica original ainda incompatível. Não é um patch oficial nem uma solução permanente.

## Índice

| Documento | Conteúdo |
|---|---|
| [01-ambiente-e-arquitetura.md](01-ambiente-e-arquitetura.md) | Hipótese, plataforma, UID, namespaces e modelo de rede |
| [02-reproducao.md](02-reproducao.md) | Procedimento detalhado desde o ADB até o primeiro pacote |
| [03-evidencias.md](03-evidencias.md) | Logs selecionados, testes, resultados e cronologia |
| [04-diagnostico-e-retomada.md](04-diagnostico-e-retomada.md) | Diagnóstico de falhas, reabertura da sessão e preservação de dados |
| [05-limitacoes-e-proximos-passos.md](05-limitacoes-e-proximos-passos.md) | Riscos, escopo da prova e caminhos de desenvolvimento |
| [06-referencias.md](06-referencias.md) | Referências públicas e origem das informações |

## Antes de começar

Este material destina-se a um dispositivo próprio de desenvolvimento, com acesso administrativo autorizado e backup dos dados. O dispositivo observado já tinha SELinux em `Permissive`; a documentação não propõe desabilitar SELinux, alterar políticas de firewall ou conceder privilégios novos ao aplicativo. Não use o procedimento como instalação convencional de produção. Não execute as montagens em um namespace global.

Os comandos foram reconstruídos a partir da sessão relatada. Pequenos controles de segurança e verificações foram adicionados ao guia; não foram reexecutados no notebook durante a produção deste ZIP. Os logs são excertos selecionados e não um transcript bruto. Identificadores de rede, código de pareamento ADB e caminhos aleatórios do APK foram omitidos.

## Resultado mínimo comprovado

```text
Bash 5.2.37(1)-release
UID 1010011 (u10_a11)
x86_64
apt 2.8.1 (x86_64)
The termux bootstrap second stage completed successfully
Exit code: 0
Hello, world!
```

# 05 — Limitações, riscos e próximos passos

## O que a prova estabelece

A incompatibilidade observada não é intrínseca a todos os binários do Termux no usuário 10. Na combinação específica testada, o prefixo legado pôde ser mapeado ao diretório real e os binários oficiais funcionaram. A instalação de um pacote adicional confirmou o uso efetivo do gerenciador de pacotes.

## O que ela não estabelece

- Não demonstra que o APK original funcione no HSUM: a interface continuou exibindo erro.
- Não demonstra compatibilidade em SELinux enforcing. O ambiente já estava permissivo, o que reduz isolamento e não representa um dispositivo Android padrão.
- Não demonstra que `runas_app` e os grupos suplementares reproduzem exatamente a identidade e os privilégios de uma Activity normal.
- Não demonstra estabilidade, funcionamento em segundo plano, sobrevivência a encerramento de processos ou reboot.
- Não demonstra compatibilidade universal com outras versões, ABIs, instalações ou ROMs.
- Não constitui instalação oficial: a extração e permissões foram realizadas manualmente, e não houve comparação exaustiva de metadados com a instalação normal.
- Não garante que todos os pacotes existentes ou futuros sejam compatíveis. Apenas bootstrap, utilitários básicos e `hello` foram verificados.

## Riscos técnicos

| Risco | Mitigação |
|---|---|
| Mascarar dados de outros aplicativos com tmpfs global | Namespace isolado e verificação de propagação antes de montar |
| Gravar em diretório real apesar de montagem temporária | Backup; não substituir instalações existentes |
| Permissões ou contexto incorretos | Usar UID real; evitar chown/chcon recursivos |
| Reexecutar postinst em estado parcial | Respeitar o lock e analisar logs |
| Exposição de ADB root | Pareamento autorizado, rede confiável, desativar ao finalizar |
| Falhas de rede e mudanças de estado | Diagnosticar sem desativar políticas de segurança |
| Perda de dados ao reinstalar APK | Backup e planejamento de compatibilidade de assinatura |

## Desenvolvimento futuro (propostas, não implementadas)

1. **Suporte upstream ao HSUM:** estudar como reconhecer o usuário interativo correto em vez de pressupor ID 0, sem enfraquecer a separação de usuários. Usar APIs de diretório do Android e preservar a validação de prefixo.
2. **Arquitetura de caminhos:** avaliar um prefixo suportado por usuário ou uma estratégia oficial de compatibilidade de caminho, sem expor dados de outros apps. Se um prefixo diferente for adotado, avaliar a necessidade de reconstruir pacotes e bibliotecas.
3. **Integração com ciclo de vida:** testar terminal iniciado por Activity/serviço apropriado, com permissões normais e políticas de foreground/background respeitadas.
4. **Testes:** comparar inicialização limpa, atualização, pacote externo, encerramento e reabertura, reboot, multiusuário e SELinux enforcing em ambiente de desenvolvimento dedicado.
5. **Persistência:** projetar uma solução suportada e revisada, em vez de adicionar montagens globais ou desativar controles do sistema.

## Critérios para considerar uma solução completa

- A interface abre e cria sessões normalmente no usuário 10.
- O ambiente não depende de root ADB nem de janela de erro para operação normal.
- Os dados de outros usuários e aplicativos permanecem isolados.
- O sistema mantém suas políticas de rede e segurança.
- O ambiente volta após reboot e passa testes de atualização de pacotes.

Até lá, a classificação correta é **prova de conceito funcional de Termux via ADB em HSUM**, não uma correção final para Googlebooks ou CapivaOS.

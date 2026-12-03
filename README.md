# Vzari Monitor

Central portátil para Windows que reúne monitoramento de hardware, diagnóstico do PC, manutenção e ferramentas para organizar sessões de jogo. A interface em preto e branco dá acesso às funções em um único executável.

## Baixar e executar

Abra a seção **Releases** deste repositório, baixe **Vzari Monitor.exe** e execute o arquivo. O aplicativo roda diretamente pelo executável, sem instalador. O controle de conta do Windows é solicitado ao abrir uma sessão administrativa pelo **Supervisor**.

## Recursos

| Área | O que você pode fazer |
| --- | --- |
| Visão geral | Acompanhar CPU, RAM, componentes detectados e temperaturas disponíveis. |
| Supervisor | Consultar versão do Windows, tempo de atividade e espaço em disco. Abrir o Gerenciador de Tarefas, o Monitor de Recursos e o Visualizador de Eventos. |
| Diagnóstico | Verificar CPU, RAM, sensores, espaço em disco, rede e DNS. Copiar o relatório para a área de transferência. |
| Limpeza | Pré-visualizar e remover temporários do usuário que estão há mais de sete dias sem alteração. A remoção exige confirmação. |
| Desempenho | Alternar entre os planos de energia disponíveis e solicitar o fechamento de aplicativos. Os controles usam os recursos do Windows. |
| Sessão gamer | Configurar o tempo de jogo e de pausa, acompanhar as sessões concluídas e usar o checklist de preparação. |
| Loja gamer | Abrir pelo WinGet os instaladores de Steam, Discord, OBS Studio, Epic Games Launcher, Xbox, 7-Zip e LibreHardwareMonitor. |
| DNS Cloudflare | Testar o DNS atual e os resolvers da Cloudflare, configurar o IPv4 do adaptador selecionado, limpar o cache e restaurar o DNS anterior. |

## Dependências por recurso

- **Windows PowerShell 5.1 e .NET Framework** sustentam o executável portátil. A versão foi testada no Windows 10.
- **Temperaturas** dependem dos sensores expostos pelo LibreHardwareMonitor ou, para GPUs NVIDIA compatíveis, pelo utilitário nvidia-smi.
- **Loja gamer** requer WinGet e internet para buscar instaladores.
- **Alterações de DNS** exigem uma sessão administrativa. A configuração IPv4 anterior fica salva localmente por adaptador para restauração.

Ao relatar um problema, informe a versão do Windows, a versão do aplicativo e os passos para reproduzir o comportamento. Revise o relatório de diagnóstico antes de anexá-lo, pois ele pode mostrar endereços da rede local.

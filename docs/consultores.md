# Documentação para Consultores

## Objetivo
Apoiar consultores na implantação do processo de contagem de inventário usando o aplicativo mobile.

## Público-alvo
- Consultores de implantação
- Analistas de processos
- Supervisores de inventário

## Pré-requisitos do cliente
- Usuários cadastrados e ativos no ERP.
- Inventários criados e vinculados à empresa.
- Itens do inventário com produtos e EANs cadastrados.
- Dispositivo móvel com câmera funcional.

## Checklist de implantação
- Validar acesso de usuário e permissões.
- Confirmar `empresaId` associado ao usuário.
- Verificar status do inventário (não concluído).
- Confirmar itens e produtos com EAN.
- Testar leitura de código com a câmera.

## Termos importantes
- Inventário: capa do inventário selecionada pelo número.
- Itens do inventário: produtos incluídos na contagem.
- Contagem: registro de movimento de estoque por item.
- Tarefa de contagem: controle de execução da contagem no backend.

## Fluxo para demonstração
1. Login com usuário do cliente.
2. Informar número do inventário.
3. Validar resumo e status.
4. Iniciar contagem.
5. Contar item por EAN e salvar.
6. Finalizar contagem.

## Cenários comuns de dúvidas
- Inventário não encontrado: verifique se pertence à empresa.
- Itens não aparecem: confirmar cadastro do inventário e itens.
- EAN não encontrado: revisar cadastro do produto.
- Câmera negada: conceder permissão no dispositivo.

## Mensagens padrão recomendadas ao cliente
- Solicitar cadastro correto de EAN e unidade de medida.
- Reforçar a necessidade de concluir inventários no ERP.
- Informar que o app usa a mesma base do sistema.

## Escalonamento
- Erros de API: verificar URLs e autenticação.
- Erros de tarefa: validar status de tarefa no backend.
- Erros de inventário: validar criação e status no ERP.

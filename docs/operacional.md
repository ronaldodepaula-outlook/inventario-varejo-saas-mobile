# Documentação Operacional

## Fluxo operacional
1. Abrir o app e fazer login.
2. Informar o número do inventário.
3. Validar dados do inventário e status.
4. Iniciar contagem.
5. Contar itens por EAN ou buscar por descrição.
6. Registrar quantidade e salvar.
7. Repetir até finalizar a contagem.
8. Finalizar tarefa de contagem.

## Regras de operação
- O inventário deve estar ativo para iniciar contagem.
- Inventário concluído é apenas leitura.
- A quantidade final por item é calculada pelas operações realizadas.

## Operações de contagem
- Adicionar: soma à quantidade atual.
- Substituir: define a quantidade atual.
- Excluir: zera a quantidade atual.

## Leitura de EAN
- O scanner aceita EAN13, EAN8, UPC-A, UPC-E e Code128.
- Em caso de falha, use busca por descrição.

## Finalização
- A ação “Finalizar” conclui a tarefa de contagem no backend.
- Após finalizar, o inventário fica somente para consulta.

## Erros operacionais e ações
- “Sessão inválida”: refaça o login.
- “Inventário não pertence à sua empresa”: confirme o número e a empresa.
- “Produto não está congelado”: item não está no inventário.
- “Permissão da câmera negada”: liberar permissão no dispositivo.

# Documentação Técnica

## Visão geral
Aplicativo mobile de contagem de inventário construído com Expo e React Native. Consome APIs REST para autenticação, inventários, itens, contagens e tarefas de contagem.

## Tecnologias
- Expo SDK 54
- React Native 0.81
- React 19
- React Navigation (Native Stack)
- AsyncStorage
- Expo Camera

## Configuração de ambiente
Arquivo `src/config.ts`:
- `API_BASE_URL`: base da API principal.
- `TASKS_API_BASE_URL`: base da API de tarefas (fallback para `API_BASE_URL`).

Variáveis de ambiente suportadas:
- `EXPO_PUBLIC_API_BASE_URL`
- `EXPO_PUBLIC_TASKS_API_BASE_URL`

## Autenticação e headers
Fluxo:
- Login em `POST /api/login` retorna token e dados de usuário/empresa.
- Token é persistido em `AsyncStorage`.
- Headers enviados nas demais chamadas:
- `Authorization: Bearer <token>`
- `Accept: application/json`
- `X-ID-EMPRESA: <empresaId>`

## Endpoints consumidos
Inventários:
- `GET /api/v1/capas-inventario/empresa/{empresaId}`
- `GET /api/capa-inventarios/{idInventario}`
- `GET /api/v1/inventarios/capa/{idInventario}`

Contagens:
- `GET /api/contagens/inventario/{idInventario}`
- `POST /api/contagens`
- `PUT /api/contagens/{idContagem}`

Tarefas de contagem:
- `GET /api/inventario/tarefas` (com query)
- `GET /api/inventario/tarefas/inventario/{idCapa}`
- `POST /api/inventario/tarefas`
- `PUT /api/inventario/tarefas/{id}/iniciar`
- `PUT /api/inventario/tarefas/{id}/retomar`
- `PUT /api/inventario/tarefas/{id}/concluir`

Observação:
- O módulo de tarefas tenta primeiro `TASKS_API_BASE_URL`. Se a rota não existir, faz fallback para `API_BASE_URL`.

## Fluxo de dados (alto nível)
1. Login armazena token, empresa e usuário.
2. Inventário é selecionado por número.
3. Resumo carrega capa, itens e contagens.
4. Ao iniciar, o app busca/abre/retoma tarefa de contagem.
5. Na contagem, o usuário salva movimentos de estoque.
6. Finalização conclui a tarefa.

## Cálculo de quantidade
Para cada item, a quantidade é calculada a partir das contagens em ordem cronológica:
- `Adicionar`: soma.
- `Substituir`: sobrescreve.
- `Excluir`: zera.

## Permissões
- Câmera: solicitada no modal de leitura de EAN.

## Tratamento de erros
- Erros HTTP são exibidos na UI com mensagens amigáveis.
- Respostas com diferentes formatos são normalizadas por `normalizeJson` e `extractList`.

## Estrutura de pastas
- `src/screens`: telas.
- `src/components`: componentes.
- `src/services`: integração API.
- `src/context`: sessão e autenticação.
- `src/navigation`: rotas.
- `src/styles`: tema e estilos.

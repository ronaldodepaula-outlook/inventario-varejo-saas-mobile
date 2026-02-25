# Contagem de Estoque (Mobile)

Aplicativo mobile (Expo + React Native) para execução de contagens de inventário, com leitura de EAN, criação de contagens e finalização de tarefas.

## Recursos principais
- Login e sessão persistida.
- Seleção de inventário por número.
- Resumo do inventário com métricas.
- Contagem de itens com operações Adicionar, Substituir e Excluir.
- Leitura de código de barras (EAN) via câmera.
- Finalização de tarefa de contagem.

## Como executar
- Instale as dependências: `npm install`
- Inicie o app: `npm run start`
- Android: `npm run android`
- iOS: `npm run ios`
- Web: `npm run web`

## Variáveis de ambiente
- `EXPO_PUBLIC_API_BASE_URL` (opcional)
- `EXPO_PUBLIC_TASKS_API_BASE_URL` (opcional)

Se não definidas, o app usa os valores padrão em `src/config.ts`.

## Documentação
- `docs/technical.md`
- `docs/consultores.md`
- `docs/operacional.md`
- `docs/desenvolvedor.md`
- `docs/github.md`

## Estrutura rápida
- `src/screens`: telas do app.
- `src/components`: componentes reutilizáveis.
- `src/services/api.ts`: chamadas HTTP e tipos de API.
- `src/context/AuthContext.tsx`: autenticação e armazenamento local.
- `src/navigation/AppNavigator.tsx`: rotas e navegação.

## Licenças e segredos
- Não versione credenciais.
- Configure URLs de API via variáveis de ambiente.

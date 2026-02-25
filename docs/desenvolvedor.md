# Documentação do Desenvolvedor

## Setup local
- Instale Node.js LTS e npm.
- Instale dependências: `npm install`.
- Inicie o app: `npm run start`.

## Scripts
- `npm run start`
- `npm run android`
- `npm run ios`
- `npm run web`

## Variáveis de ambiente
- `EXPO_PUBLIC_API_BASE_URL`
- `EXPO_PUBLIC_TASKS_API_BASE_URL`

## Estrutura do projeto
- `App.tsx`: root do app.
- `src/navigation/AppNavigator.tsx`: stack de navegação.
- `src/context/AuthContext.tsx`: sessão, login e logout.
- `src/services/api.ts`: contratos e chamadas de API.
- `src/screens`: Login, Inventário, Resumo, Contagem.
- `src/components`: modais e componentes reutilizáveis.
- `src/styles/theme.ts`: cores e espaçamentos.

## Navegação
- Login é mostrado quando não há token.
- Telas principais: Inventário, Resumo, Contagem.

## Estado e persistência
- Autenticação é armazenada em `AsyncStorage`.
- Estados de tela usam React `useState` e `useMemo`.

## Integração com API
- `Authorization` com Bearer token.
- `X-ID-EMPRESA` obrigatório para requests do ERP.
- Normalização de resposta em `normalizeJson` e `extractList`.

## Scanner
- Usa `expo-camera` com permissão solicitada no modal.

## Builds com EAS
Configuração em `eas.json`:
- `development`: cliente de desenvolvimento e APK interno.
- `preview`: APK interno.
- `production`: APK com auto incremento.

## Testes
- Não há suíte de testes configurada.
- Testes manuais recomendados após mudanças em fluxo de contagem.

## Observabilidade
- Logs de tarefas são exibidos no console em modo dev.

## Boas práticas sugeridas
- Validar mensagens de erro retornadas da API.
- Evitar hardcode de URLs e chaves.
- Manter tipagens das respostas atualizadas.

# Documentação GitHub

## Objetivo
Padronizar colaboração, revisão e entrega do app mobile.

## Estrutura recomendada
- `main`: branch estável.
- `develop`: integração contínua (se adotado).
- `feature/*`: novas funcionalidades.
- `fix/*`: correções.
- `release/*`: preparação de versão.

## Pull Requests
- Descrever o problema e a solução.
- Incluir passos de teste manual.
- Referenciar issue quando existir.

## Commits
- Mensagens objetivas.
- Sugestão de padrão: `tipo: descrição`.

## Releases
- Tag com versão do app.
- Atualizar `app.json` e `package.json` quando necessário.

## EAS
- Builds configurados em `eas.json`.
- Usar `eas build --profile development|preview|production`.

## Issues
- Descrever cenário, passos e resultado esperado.
- Incluir logs ou prints quando possível.

## Observações
- Se o time já possui processo de GitHub definido, siga o padrão existente.

# chore: TypeScript refactor and componentization

## Resumo
Converte a aplicação para TypeScript e refatora a UI em componentes reutilizáveis. Adiciona um hook `useLocale` para detecção de locale e formatação monetária via `Intl`. Inclui também um `package.json` básico, `tsconfig.json` e estrutura de pastas com componentes tipados.

## Principais mudanças
- Adiciona entrada tipada `App.tsx`.
- Componentes isolados em `src/components/`:
  - `Header.tsx`
  - `PortfolioSummary.tsx`
  - `RiskMeter.tsx`
  - `PerformanceChart.tsx`
  - `TipsOrGreeks.tsx`
- Hook `src/utils/locale.ts` (detecção de locale + formatters).
- Tipos compartilhados em `src/types/index.ts`.
- Tema centralizado `src/theme/Colors.ts`.
- `tsconfig.json` para checagem TypeScript.
- `package.json` com dependências básicas (Expo-oriented).

## Por que essa mudança
- Melhor organização do código e separação de responsabilidades.
- Tipagem estática melhora a manutenção e reduz bugs.
- `useLocale` centraliza detecção de idioma/locale e formatação (Intl).
- Facilita evolução (tests, CI, integração com backend, etc).

## Como testar localmente

1. Crie a branch local (se ainda não criou):
```bash
git checkout -b feature/typescript-refactor
```

2. Aplique o patch (se for usar o patch gerado):
```bash
# salve files.patch na raiz e depois:
git apply files.patch
```

3. Instale dependências:

- Expo (recomendado / managed workflow):
```bash
expo install react-native-svg react-native-chart-kit @expo/vector-icons
npm install react-native-localize
npm install
```

- React Native CLI (bare workflow):
```bash
npm install
# depois no iOS
cd ios && pod install && cd ..
```

4. Validar TypeScript e lint:
```bash
npm run tsc
npm run lint
```

5. Rodar app:
- Expo:
```bash
npm run start
npm run ios   # ou npm run android
```
- RN CLI:
```bash
npx react-native run-ios
npx react-native run-android
```

## Checklist para revisão
- [ ] Build/compilação TypeScript sem erros (`npm run tsc`).
- [ ] App inicia no simulador/dispositivo (iOS e Android).
- [ ] Gráfico renderiza (verificar `react-native-svg`).
- [ ] Locale detectado e valores formatados (mude o idioma do simulador).
- [ ] Toggle Iniciante/Avançado funciona (dicas vs Greeks).
- [ ] FAB existe e tem `accessibilityLabel` (ação placeholder).
- [ ] Dependências necessárias adicionadas/aceitáveis para o projeto.

## Notas importantes / questões conhecidas
- O hook `useLocale` tenta usar `react-native-localize` quando disponível e faz fallback para `NativeModules`. Recomenda-se instalar `react-native-localize`.
- `Intl` é usado para formatação. Em dispositivos Android muito antigos pode faltar suporte total a Intl; nesse caso aplicar polyfill.
- Alguns pacotes podem não ter tipagens oficiais — há casts `as any` temporários (ex.: `react-native-chart-kit`). Se preferir, adicionamos declarações de módulo em `/src/@types`.
- `package.json` proposto é orientado para Expo. Se estiver usando um projeto bare RN, ajuste a seção `main`/scripts conforme necessário (remova expo e ajuste versões de `react-native`/`react`).

## Scripts úteis
- `npm run tsc` — verifica tipos
- `npm run lint` — roda ESLint
- `npm run start` — Expo dev server (se usar Expo)

## Próximos passos sugeridos
- Substituir mocks por integração real com backend (fetch/axios) e adicionar estados de loading/erro.
- Converter bibliotecas sem tipagens (criar declarações) ou instalar tipos oficiais quando disponíveis.
- Adicionar testes unitários (Jest) e E2E (Detox / Playwright).
- Implementar navegação/modal aberto pelo FAB.

---

Se quiser, eu também:
- incluo um arquivo `PR_DESCRIPTION.md` traduzido/mais longo,  
- gero declarações de módulos para bibliotecas sem tipagem, ou  
- adapto `package.json` para projeto bare React Native (sem Expo).

Escolha uma opção ou aprove o PR assim que estiver satisfeito.  
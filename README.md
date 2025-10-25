
# plataforma-sustentavel

Projeto front-end React + Vite + Tailwind para a Plataforma Sustentável — Praça Santa Rita (Guaratinguetá).
Conteúdo gerado automaticamente pelo assistente para uso no seu projeto de extensão.

## Como rodar localmente

Pré-requisitos:
- Node.js (>=18)
- npm

```bash
# instalar dependências
npm install

# rodar em desenvolvimento
npm run dev
```

Site rodará em `http://localhost:5173` (ou outra porta indicada pelo Vite).

## Estrutura
- `index.html` - ponto de entrada
- `src/` - código fonte
  - `main.jsx` - bootstrapping
  - `App.jsx` - roteamento simples por estado
  - `components/` - componentes: Home, MapPoints, Chatbot, ReportForm, Events, ReportsView
- `tailwind.config.cjs` e `postcss.config.cjs` - configuração Tailwind

## Observações
- O modo claro/escuro é automático pelo `prefers-color-scheme` e Tailwind `darkMode: 'media'`.
- Dados persistidos (relatórios) em `localStorage` sob a chave `sr_reports`.
- O mapa é demonstrativo; integração com Leaflet/Mapbox pode ser adicionada posteriormente.
- Para publicar, rode `npm run build` e envie a pasta `dist` ao Netlify/Vercel.

Boa sorte com o projeto! — Se quiser eu incluo integração com Leaflet ou Firebase na próxima etapa.

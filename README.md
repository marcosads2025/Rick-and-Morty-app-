# Rick and Morty — Explorador do Universo

Aplicação web para explorar personagens, episódios e localizações da série Rick and Morty, consumindo a API pública do Rick and Morty.

## O que faz

- **Personagens**: lista com filtro por nome e por status (vivo, morto ou desconhecido)
- **Episódios**: lista com filtro por temporada
- **Localizações**: lista com filtro por tipo
- **Favoritos**: personagens favoritos salvos no `localStorage` do navegador
- **Modo escuro**: alternância entre tema claro e escuro

## Tecnologias

- React 19, TypeScript e Vite
- Tailwind CSS e componentes shadcn/ui
- Wouter (roteamento) e Lucide (ícones)
- API pública do Rick and Morty (`rickandmortyapi.com`)

## Como rodar

Pré-requisitos: Node.js 18+ e pnpm.

```bash
pnpm install
pnpm dev
```

O app abre automaticamente no navegador. Para produção:

```bash
pnpm build
pnpm start
```

## Estrutura

```
.
├── client/src/   # Frontend React (components, pages, contexts, hooks)
├── patches/      # Patches de dependências
└── package.json  # Dependências e scripts
```

# Portfólio — Antônio Cavalcante

Portfólio profissional: Next.js 16 (App Router) + Tailwind CSS v4 + Framer Motion. Tipografia editorial, dark mode por padrão e i18n PT/EN client-side sem dependências.

**Construído de ponta a ponta com meu próprio pipeline multi-agente para Claude Code** ([pipeline-Claude](https://github.com/Carloscavalcante97/pipeline-Claude)): Triagem → Planner → Builder → E2E → Verifier → Committer, com gates entre estágios e aprovação humana. Os handoffs de cada run estão em [`.pipeline/history/`](.pipeline/history/).

## Stack

- **Next.js 16** (App Router, RSC por padrão, site 100% estático)
- **Tailwind CSS v4** — design tokens via CSS vars (`@theme inline`), dark/light com `@custom-variant`
- **Framer Motion** — reveals por scroll, botões magnéticos e barra de progresso
- **next-themes** — dark default, toggle persistido

## Rodar

```bash
pnpm install
pnpm dev
```

## Deploy

Vercel — `pnpm build` gera tudo estático.

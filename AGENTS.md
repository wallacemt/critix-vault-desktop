# AGENTS.md — Critix Vault Desktop

Biblioteca local de filmes e séries com interface de streaming. Arquitetura detalhada (streaming, player, transcode, banco): [`CLAUDE.md`](CLAUDE.md).

## Publicação

| Canal | Onde |
| --- | --- |
| Microsoft Store (canal principal) | publicado — https://apps.microsoft.com/store/detail/9NN8QWP08TXP (identidade `WallaceSantana.CritixVault`, publisher `Critix`) |
| Landing page | https://critix.wallacedev.com.br/critix-vault (repositório separado; renderizada no cliente, lista as versões pela API do GitHub) |
| GitHub Releases | https://github.com/wallacemt/critix-vault-desktop/releases — NSIS, MSI, AppImage, deb, dmg; `latest.json` alimenta o updater |
| Backend | Critix API, `https://api-critix.wallacedev.com.br` (repo `wallacemt/critix-backend`) |

O nome dos assets de release é consumido pela landing e pelo updater: não renomear sem ajustar os dois.

## Stack

Tauri 2 (Rust) + Next.js 16 (App Router, `output: standalone`) + React 19 + Tailwind 4 + Zustand + Prisma 7 / `better-sqlite3` + Vidstack. **Gerenciador: `bun`.** Node 24 (ABI 137).

## Estrutura

| Caminho | Conteúdo |
| --- | --- |
| `src/app/(app)/` | telas; `src/app/api/` rotas (dados, streaming, HLS/transcode, proxy externo) |
| `src/components/`, `src/context/`, `src/hooks/`, `src/stores/` | UI e estado |
| `src/services/` | camada cliente (API ou `invoke` do Tauri) |
| `src/lib/` | Prisma + migrations no startup, streaming/path guard, ffmpeg |
| `src/__tests__/` | testes |
| `src-tauri/src/` | comandos Rust, watcher, `server.rs` (sobe o Next em produção, porta 1422) |
| `src-tauri/packaging/AppxManifest.xml` | manifesto MSIX da Store |
| `prisma/` | schema e migrations |
| `scripts/` | ignorado pelo git, exceto `prepare-build.mjs` e `util.js` (`build-msix.ps1` é só local) |
| `docs/` | `tech/`, `security/`, `blueprints/`, `tasks.md` (backlog) |

## Comandos

```bash
bun run dev           # Next em localhost:3000
bun run tauri:dev     # app completo
bunx prisma generate  # antes de build/typecheck em instalação limpa
bun run build         # build do Next
bun run build:app     # instalador
for f in src/__tests__/*.test.ts; do bun "$f"; done   # testes (scripts com assert; `bun test` conta 0)
bun run typecheck     # tsc local (npx/bunx tsc não funcionam)
```

Não há linter configurado.

No WSL, builds e testes pesados podem rodar pelo Windows (`/mnt/c/Windows/System32/cmd.exe /c "cd /d E:\... && ..."`).

## CI e release (`.github/workflows/`)

| Workflow | Gatilho | Faz |
| --- | --- | --- |
| `ci.yml` | push/PR em `main`, `develop` | install travado, prisma, `bun run build`, typecheck e testes (sem cargo) |
| `cd.yml` | manual | cria a release e sobe instaladores; faz push de `release-update.yml` |
| `release-update.yml` | manual | recompila os assets de uma release existente |
| `tauri-updater-release.yml` | tag `v*` / manual | artefatos assinados e `latest.json` |
| `msix-build.yml` | tag `v*` / manual | gera o MSIX; o envio ao Partner Center é manual |

Versão a alterar em conjunto: `package.json`, `src-tauri/tauri.conf.json`, `src-tauri/Cargo.toml`. A do MSIX tem quatro partes (`x.y.z.0`).

## Armadilhas

- A versão do Node precisa bater em `scripts/prepare-build.mjs`, `scripts/build-msix.ps1` e `msix-build.yml`; senão o app instalado quebra com `ERR_DLOPEN_FAILED`.
- Pacotes `@tauri-apps/*` (npm) e crates `tauri*` (Cargo) precisam ficar no mesmo minor; por isso os do npm usam `~` (um `bun update` solto quebraria o `tauri build`).
- `reactStrictMode: false` é obrigatório (Vidstack).
- `import "server-only"` em módulos com Prisma/`fs`; `@tauri-apps/api` só por import dinâmico.
- Rotas que recebem caminho de arquivo passam por `resolveAndGuardPath()`.
- Há dois lockfiles: `bun.lock` (usado no build) e `package-lock.json` (lido pelo Dependabot). Atualize os dois juntos (`bunx npm@11 install --package-lock-only`, numa pasta só com `package.json`, sem o lock antigo).
- Working tree em `/mnt/e` usa CRLF; confira o diff com `git diff --ignore-space-at-eol`.

## Git

Commit e push só quando pedidos. Nunca `--no-verify`.

<!-- BEGIN:nextjs-agent-rules -->

## This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

<!-- BEGIN:nextjs-agent-upgrade -->

## Next.js upgrade reminders

Upgrade reminders emitted by this project's installed Next.js CLI during `next dev` or `next build` are part of the `experimental.agentUpgrade` workflow. Follow these reminders' instructions while respecting user instructions declining upgrades.

<!-- END:nextjs-agent-upgrade -->

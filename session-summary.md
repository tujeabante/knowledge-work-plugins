# Session Summary — 2026-03-05

## Cíl

Vytvořit scaffolding Next.js projektu a pushovat ho do GitHub repozitáře:
**https://github.com/tujeabante/techdd-tool.git**

---

## Co bylo hotovo

### 1. Scaffold Next.js 15 projektu

Vytvořena struktura projektu v `/tmp/techdd-tool/` s těmito soubory:

| Soubor | Popis |
|---|---|
| `package.json` | Závislosti: Next.js 15, React 19, TypeScript, Tailwind CSS |
| `tsconfig.json` | TypeScript konfigurace s App Router a path alias `@/*` |
| `next.config.ts` | Základní Next.js config |
| `tailwind.config.ts` | Tailwind konfigurace pro App Router |
| `postcss.config.mjs` | PostCSS pro Tailwind |
| `src/app/globals.css` | Tailwind direktivy |
| `src/app/layout.tsx` | Root layout s metadata |
| `src/app/page.tsx` | Úvodní stránka |
| `.gitignore` | Standardní Next.js gitignore |
| `README.md` | Popis projektu |

**Tech stack:** Next.js 15, TypeScript, Tailwind CSS, App Router, `src/` adresář

### 2. Git commit

Commit byl vytvořen lokálně (bez GPG signing):
```
Initial Next.js 15 project scaffold with TypeScript and Tailwind CSS
```

---

## Co se nepodařilo

### Push na GitHub

Push selhal — prostředí nemá k dispozici:
- SSH klíče
- GitHub CLI (`gh`)
- `GITHUB_TOKEN` / `GH_TOKEN` environment proměnné

---

## Jak dokončit (na vlastním počítači)

```bash
git clone https://github.com/tujeabante/techdd-tool.git
cd techdd-tool

npx create-next-app@latest . \
  --typescript \
  --tailwind \
  --eslint \
  --app \
  --src-dir \
  --import-alias "@/*"

git add -A
git commit -m "Initial Next.js 15 scaffold with TypeScript and Tailwind"
git push origin main
```

---

## Další kroky (nová session)

- [ ] Definovat datový model (nemovitosti, due diligence šablony)
- [ ] Navrhnout UI architekturu (dashboard, formuláře, reporty)
- [ ] Integrace Supabase (databáze + auth)
- [ ] Vygenerovat komponentový strom
- [ ] Implementovat první feature (nahrání nemovitosti)

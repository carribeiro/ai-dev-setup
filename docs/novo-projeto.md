# Checklist: começar um projeto do zero

Ordem que respeita as regras de ouro de [git-github.md](git-github.md) e o
layout de [layout-de-pastas.md](layout-de-pastas.md).

## 1. Perguntar antes de criar

**Sempre confirmar com a pessoa, nunca inferir:**

1. O repo é **pessoal** (`carribeiro`) ou da org **FazMakerspace**?
2. Qual o **nome exato** do repositório?
3. **Público** ou **privado**?

## 2. Criar as pastas no layout novo

```bash
PROJ=projeto-x
mkdir -p ~/claude-work/$PROJ/main
cd ~/claude-work/$PROJ/main
git init -b main
```

## 2b. Criar a ficha da worktree no container

Criar `~/claude-work/$PROJ/main.md` (no **container**, ao lado da pasta `main/`)
com quem criou, quando e por quê — incluindo o **resumo do projeto conforme
definido na criação**. Template em [ficha-de-worktree.md](ficha-de-worktree.md).

Por ficar no container, que não é repo git, a ficha nunca é versionada.

## 3. Criar o repo remoto e adicionar o `origin` ANTES do primeiro commit

```bash
gh repo create <owner>/<repo> --public --description "..."
git remote add origin https://github.com/<owner>/<repo>.git
```

## 4. Conferir a identidade

```bash
git config user.email
```

Deve mostrar `carribeiro@gmail.com` (pessoal) ou
`carlos@fazmakerspace.com.br` (FazMakerspace). Se não bater, o remote está
errado ou faltando.

## 5. Primeiro commit e push

```bash
git add .
git commit -m "Commit inicial"
git push -u origin main
```

## 6. Criar o `CLAUDE.md` do projeto

Mínimo recomendado:

```markdown
# <Projeto>

## Contexto
<o que é, para quem, qual problema resolve>

## Padrões
Este projeto segue os padrões de https://github.com/carribeiro/ai-dev-setup

## Comandos
- Build: ...
- Testes: ...
- Lint: ...
```

## 7. `.gitignore`

Criar antes do primeiro commit, para não versionar lixo:

```bash
gh api /gitignore/templates/Python --jq .source > .gitignore   # ou Node, etc.
```

Acrescentar sempre:

```gitignore
.env
.venv/
*.local
```

# Layout de pastas de projetos

Pastas raiz por ferramenta:

- `~/claude-work/` — projetos desenvolvidos com Claude Code
- `~/antigravity/` — projetos desenvolvidos com Antigravity

O e-mail de commit **não depende dessas pastas** — depende do remote
(ver [git-github.md](git-github.md)).

---

## Layout ANTIGO (projetos legados)

Nos projetos criados **antes** desta convenção, a raiz do repositório git fica
na própria pasta do projeto, direto dentro da pasta da ferramenta:

```
~/claude-work/
   projeto-legado/        ← raiz do repo git (.git aqui dentro)
      <arquivos do projeto>
```

**Problema:** ao criar worktrees desse projeto, elas acabam **soltas na raiz da
pasta da ferramenta**, misturadas com as pastas dos outros projetos — o que gera
confusão sobre o que é projeto e o que é worktree de quê.

---

## Layout NOVO (recomendado)

Cada projeto novo tem uma **pasta-container** que **não é** um repositório git —
guarda apenas arquivos **locais que não vão para o repo** (anotações, scratch,
env local). Dentro dela, **uma subpasta por worktree ativa**, sendo a worktree
default a pasta **`main`** (ou o nome da branch/tag padrão do repositório):

```
~/claude-work/
   projeto-x/             ← container do projeto (NÃO é repo git; só arquivos locais)
      main.md             ← ficha da worktree main (local, nunca versionada)
      main/               ← worktree default (branch main) = raiz do repo git
      feature-y.md        ← ficha da worktree feature-y
      feature-y/          ← worktree de outra branch
      experimento-z.md
      experimento-z/
```

Cada worktree tem uma **ficha** de mesmo nome no container, registrando quem a
criou, quando e por quê. Como o container não é repo git, a ficha nunca entra em
commit — ver [ficha-de-worktree.md](ficha-de-worktree.md).

**Vantagens:**

- Worktrees ficam **agrupadas dentro do projeto**, não espalhadas na raiz da
  ferramenta.
- A pasta-container fica praticamente vazia — fácil distinguir "projeto" de
  "worktree".
- A worktree default tem nome previsível (`main`), fácil de encontrar/scriptar.

### Comandos

Clonar um projeto já nesse layout:

```bash
git clone <url> ~/claude-work/projeto-x/main
```

Criar worktrees adicionais:

```bash
git -C ~/claude-work/projeto-x/main worktree add ../feature-y feature-y
# e criar a ficha ~/claude-work/projeto-x/feature-y.md (ver ficha-de-worktree.md)
```

Listar e remover worktrees:

```bash
git -C ~/claude-work/projeto-x/main worktree list
git -C ~/claude-work/projeto-x/main worktree remove ../feature-y
```

---

## Onde abrir a sessão do Claude Code

Abra a sessão **na worktree** (ex.: `~/claude-work/projeto-x/main`), não no
container — assim o Claude enxerga o repositório git e o `CLAUDE.md` do projeto.

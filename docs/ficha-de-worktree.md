# Ficha de worktree (`<nome-da-worktree>.md`)

**Convenção:** para cada worktree, o **container do projeto** guarda um arquivo
com o mesmo nome da pasta da worktree + `.md`, registrando **quem criou, quando
e por quê**.

```
~/claude-work/projeto-x/       ← container (NÃO é repo git)
   main.md                     ← ficha da worktree main
   main/                       ← worktree default = raiz do repo git
   feature-y.md                ← ficha da worktree feature-y
   feature-y/
   experimento-z.md
   experimento-z/
```

A ficha fica **ao lado** da worktree, nunca dentro dela. Como o container não é
um repositório git, a ficha é sempre e automaticamente **local**: não entra em
commit, não aparece em diff, não precisa de `.gitignore` nem de
`.git/info/exclude`. É evidência de controle da máquina, não conteúdo do projeto.

## Por que

Worktrees se acumulam. Meses depois é comum olhar para `experimento-z/` e não
lembrar o que era, se ainda importa, ou se pode apagar. A ficha responde isso
sem arqueologia de git log.

Bônus do arquivo ficar no container: um `ls` do projeto mostra ficha e worktree
lado a lado — e uma ficha **sem** a pasta correspondente denuncia worktree
removida sem limpeza (ou vice-versa: pasta sem ficha = worktree órfã).

Na worktree default (`main.md`), a ficha também guarda o **resumo do projeto
como foi definido na criação** — a intenção original, que costuma se perder.

## Template

```markdown
# Worktree: <nome>

| Campo | Valor |
|-------|-------|
| **Worktree** | `<nome-da-pasta>` |
| **Repositório** | <url> |
| **Branch** | `<branch>` |
| **Criada por** | <pessoa> (via <ferramenta>) |
| **Criada em** | <AAAA-MM-DD HH:MM TZ> |
| **Status** | ativa / pausada / concluída (pode remover) |

## Por que existe

<o problema que esta worktree resolve; issue/PR relacionado, se houver>

## Notas

<decisões, pendências, o que falta para poder apagar>
```

## Ao criar uma worktree nova

```bash
cd ~/claude-work/projeto-x/main
BR=feature-y
git worktree add ../$BR -b $BR
# criar a ficha no container, ao lado da worktree:
#   ~/claude-work/projeto-x/$BR.md   (ver template acima)
```

## Manutenção

Cruzar as worktrees registradas no git com as fichas do container:

```bash
git -C ~/claude-work/projeto-x/main worktree list
ls ~/claude-work/projeto-x/*.md
```

Worktree com status `concluída` — ou pasta sem ficha nenhuma — é candidata a
remoção:

```bash
git -C ~/claude-work/projeto-x/main worktree remove ../feature-y
rm ~/claude-work/projeto-x/feature-y.md
```

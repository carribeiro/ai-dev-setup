# Dicas de uso do Claude Code

Documento vivo — acrescentar dicas conforme forem aparecendo na prática.

## CLAUDE.md — a peça central

O Claude carrega automaticamente arquivos `CLAUDE.md` como instruções. Há uma
hierarquia, do mais geral para o mais específico:

| Arquivo | Escopo |
|---------|--------|
| `~/.claude/CLAUDE.md` | Todos os projetos desta máquina (convenções pessoais) |
| `<repo>/CLAUDE.md` | O projeto (versionado — vale para quem clonar) |
| `<subpasta>/CLAUDE.md` | Só aquela subpasta |

**Boas práticas:**

- Instruções **curtas e imperativas**. O CLAUDE.md compete por contexto com o
  código; texto longo dilui.
- Colocar no CLAUDE.md o que **não dá para descobrir lendo o código**: decisões,
  restrições, comandos do projeto, "não mexa em X".
- Não repetir o que o código já diz (estrutura de pastas, nomes de funções).
- `/init` gera um CLAUDE.md inicial a partir do codebase — bom ponto de partida.

## Comandos e atalhos úteis

| Comando | O que faz |
|---------|-----------|
| `! <comando>` | Roda um comando no shell da sessão; a saída entra no contexto. Único jeito de rodar coisas **interativas** (ex.: `! gh auth login`) |
| `/init` | Gera o `CLAUDE.md` do projeto |
| `/clear` | Limpa o contexto — usar ao trocar de tarefa |
| `/config` | Ajustes rápidos (tema, modelo) |
| `/fast` | Liga/desliga o modo rápido (mesmo Opus, saída mais veloz) |
| `/code-review` | Revisa o diff da branch atual |
| `/security-review` | Revisão de segurança das mudanças pendentes |

## Modo de planejamento

Para tarefas grandes, peça um **plano antes da execução**. O Claude pesquisa o
código sem editar nada e apresenta um plano para aprovação. Evita retrabalho em
mudanças que tocam muitos arquivos.

## Permissões (`settings.json`)

Cada aprovação repetida de comando é atrito. Vale manter uma allowlist de
comandos read-only (`git status`, `ls`, `rg`, testes) em
`.claude/settings.json` do projeto, ou em `~/.claude/settings.json` para valer
em todos.

A skill `/fewer-permission-prompts` varre o histórico e sugere a allowlist.

## Skills

Skills são conjuntos de instruções empacotadas para um tipo de tarefa
(um checklist de review, um passo-a-passo de deploy, um fluxo do repo).
Ficam em `.claude/skills/` e são invocadas com `/<nome>`.

Vale criar skill quando um procedimento se repete e tem passos que é fácil
esquecer.

## Subagentes

Para buscas amplas ("onde está X em todo o repo?") o Claude pode disparar
subagentes que leem muitos arquivos e devolvem só a conclusão — sem poluir o
contexto principal com os arquivos inteiros.

## Worktrees

Combinam bem com o [layout novo de pastas](layout-de-pastas.md): uma sessão do
Claude por worktree, cada uma em uma branch, sem uma atrapalhar a outra.

## Hábitos que rendem

- **Uma tarefa por sessão.** `/clear` entre tarefas diferentes.
- **Peça verificação, não só código.** "rode os testes e me mostre a saída"
  vale mais do que confiar no "pronto, funcionando".
- **Commits pequenos.** Facilita revisar o que a IA fez e reverter um pedaço.
- **Aponte arquivos específicos** quando souber onde está a coisa — economiza
  busca e contexto.

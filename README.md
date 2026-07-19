# ai-dev-setup

Dicas de uso do **Claude Code** e configuração de ambiente para desenvolvimento
de aplicativos, sistemas e ferramentas usando IA.

Este repositório é a **referência central**: ao iniciar um projeto novo com
Claude (ou outra ferramenta de IA), aponte para cá para manter o mesmo padrão de
desenvolvimento.

## Índice

| Documento | Assunto |
|-----------|---------|
| [docs/git-github.md](docs/git-github.md) | Identidade de commits (dois e-mails), login do `gh`, regras ao criar/clonar repos |
| [docs/layout-de-pastas.md](docs/layout-de-pastas.md) | Organização das pastas de projeto e worktrees |
| [docs/ficha-de-worktree.md](docs/ficha-de-worktree.md) | O arquivo `<nome-da-pasta>.md` que registra quem criou a worktree, quando e por quê |
| [docs/claude-code.md](docs/claude-code.md) | Dicas de uso do Claude Code: CLAUDE.md, skills, permissões, comandos |
| [docs/novo-projeto.md](docs/novo-projeto.md) | Checklist para começar um projeto do zero |

## Como usar em um projeto novo

No `CLAUDE.md` do projeto novo, inclua uma referência a este repositório:

```markdown
Os padrões de ambiente e de uso de IA deste projeto seguem
https://github.com/carribeiro/ai-dev-setup — consulte antes de configurar
git, criar repositórios ou definir a estrutura de pastas.
```

## Convenções deste repositório

- Documentos em **português**, em `docs/`, um assunto por arquivo.
- Nomes de arquivo em `kebab-case`.
- Preferir exemplos executáveis (blocos de comando) a descrições longas.

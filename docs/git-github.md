# Git + GitHub (gh)

Configuração de identidade de commits e uso do `gh`. Vale para qualquer projeto
e qualquer ferramenta (Claude Code, Antigravity, terminal). Serve tanto para
consulta humana quanto para um agente de IA seguir.

---

## 1. Identidade de commits (dois e-mails, escolha automática)

A máquina usa **duas identidades de e-mail**, escolhidas automaticamente pelo
**remote do repositório** (não pela pasta):

| Contexto | Nome | E-mail |
|----------|------|--------|
| **Padrão** (projetos pessoais) | Carlos Ribeiro | `carribeiro@gmail.com` |
| **Repos da organização FazMakerspace** | Carlos Ribeiro | `carlos@fazmakerspace.com.br` |

A troca é feita pelo `includeIf "hasconfig:remote.*.url:..."` do git (2.36+).
Qualquer repositório cujo `origin` seja `github.com/FazMakerspace/...` usa o
e-mail da organização **automaticamente** — não importa em qual pasta esteja.

### Arquivos que implementam isso

**`~/.gitconfig`** (trecho relevante):

```ini
[user]
	name = Carlos Ribeiro
	email = carribeiro@gmail.com

[includeIf "hasconfig:remote.*.url:https://github.com/FazMakerspace/**"]
	path = ~/.gitconfig-fazmakerspace
[includeIf "hasconfig:remote.*.url:git@github.com:FazMakerspace/**"]
	path = ~/.gitconfig-fazmakerspace
```

**`~/.gitconfig-fazmakerspace`** (sobrescreve só o e-mail):

```ini
[user]
	email = carlos@fazmakerspace.com.br
```

> Há duas regras `includeIf` porque o remote pode estar em formato HTTPS
> (`https://github.com/FazMakerspace/...`) ou SSH
> (`git@github.com:FazMakerspace/...`). Ambas apontam para o mesmo arquivo.

---

## 2. Regras de ouro (ao criar/clonar repositórios)

**⚠️ 0 — Ao CRIAR um repositório, confirme SEMPRE a organização e o nome.**
Antes de rodar `gh repo create` (ou equivalente), **pergunte e confirme com a
pessoa** (a) se o repo é **pessoal** (`carribeiro`) ou da org **FazMakerspace**,
e (b) o **nome exato** do repositório. **Não infira pelo conteúdo da pasta** —
nem sempre dá pra saber a quem o projeto pertence só olhando os arquivos. Essa
regra vale especialmente para agentes de IA: nunca assuma o destino; confirme.

**⚠️ 1 — O e-mail só troca depois que o remote existe.**
Em `git clone` isso é automático (o remote nasce junto com o clone). Mas ao
criar um projeto **novo** com `git init`, o remote ainda não existe, então os
primeiros commits sairiam com o e-mail **pessoal**. Ordem segura para um repo
novo da FazMakerspace:

```bash
git init
git remote add origin https://github.com/FazMakerspace/<projeto>.git
# só então:
git add . && git commit -m "..."
```

**⚠️ 2 — Sempre confira a identidade no primeiro commit de cada repo:**

```bash
git config user.email
```

**⚠️ 3 — Case sensível.** A regra casa com `FazMakerspace` exatamente. Se algum
remote vier com outra grafia (ex.: tudo minúsculo), é preciso acrescentar o
padrão correspondente (ver seção 4).

**✅ Worktrees funcionam sozinhas.** Uma worktree herda o remote do repositório
principal, então o e-mail correto é aplicado mesmo que a worktree esteja numa
pasta completamente diferente.

---

## 3. Login do GitHub CLI (gh)

O login é **interativo** e deve ser feito pela pessoa (envolve credenciais —
um agente não faz isso). Conta usada: **carribeiro@gmail.com**.

```bash
gh auth login
```

Respostas recomendadas:

- **What account do you want to log into?** → `GitHub.com`
- **Preferred protocol for Git operations?** → `HTTPS`
- **Authenticate Git with your GitHub credentials?** → `Yes`
  *(isso configura o credential helper do git automaticamente)*
- **How would you like to authenticate?** → `Login with a web browser`
  → copie o código exibido no navegador logado com a conta certa.

Conferir depois:

```bash
gh auth status
```

> No Claude Code, para rodar um comando interativo dentro da sessão, digite-o
> no prompt com o prefixo `!`, ex.: `! gh auth login`.

---

## 4. Como adicionar OUTRA organização no futuro

Digamos uma org `NovaOrg` com e-mail `carlos@novaorg.com`:

```bash
# 1) arquivo com o e-mail da nova org
printf '[user]\n\temail = carlos@novaorg.com\n' > ~/.gitconfig-novaorg

# 2) as duas regras (HTTPS e SSH) apontando pra ele
git config --global \
  'includeIf.hasconfig:remote.*.url:https://github.com/NovaOrg/**.path' \
  '~/.gitconfig-novaorg'
git config --global \
  'includeIf.hasconfig:remote.*.url:git@github.com:NovaOrg/**.path' \
  '~/.gitconfig-novaorg'
```

Troque `NovaOrg` (grafia exata do GitHub) e o e-mail conforme o caso.

---

## 5. Diagnóstico rápido

```bash
# Qual e-mail está valendo AQUI (rode dentro do repo):
git config user.email

# De onde vem esse valor (mostra o arquivo/linha de origem):
git config --show-origin user.email

# Ver todas as regras includeIf configuradas:
git config --global --get-regexp '^includeIf'

# Ver o remote do repo atual:
git remote -v
```

Se o e-mail resolvido não bater com o esperado, quase sempre é: (a) o remote
ainda não foi adicionado, ou (b) a grafia da org no remote difere da regra.

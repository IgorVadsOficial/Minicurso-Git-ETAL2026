# 🚀 Git e GitHub sem medo

Material pratico do minicurso **Git e GitHub: do primeiro commit ao primeiro conflito**, realizado no ETAL 2026.

Neste minicurso, todos os exercicios usam o projeto **Lanchonete do Commit**, disponibilizado neste repositorio. O objetivo e aprender o fluxo essencial de Git e GitHub criando commits, branches, merges, pull requests, reviews e resolvendo conflitos em equipe.

## 🎯 Objetivos

Ao final da pratica, voce tera conseguido:

- configurar e identificar um repositorio Git;
- criar commits pequenos e com mensagens claras;
- trabalhar com branches sem alterar diretamente a `main`;
- enviar e buscar alteracoes no GitHub;
- desfazer alteracoes com seguranca;
- resolver conflitos de merge;
- abrir, revisar e mesclar pull requests;
- trabalhar em equipe com o GitHub Flow.

## 🧰 Requisitos

- Git instalado;
- conta no GitHub;
- terminal Git Bash, Linux ou macOS;
- VS Code ou outro editor de texto.

Confira a instalacao:

```bash
git --version
```

## ⚙️ Configuracao inicial

Configure o Git com o nome e o e-mail da sua conta do GitHub:

```bash
git config --global user.name "Seu Nome"
git config --global user.email "voce@email.com"
git config --global init.defaultBranch main
git config --global pull.rebase false
git config --global core.editor "code --wait"
```

Confira a configuracao:

```bash
git config --global --list
```

## 🍔 Projeto da pratica

O [cardapio.md](cardapio.md) representa o projeto da lanchonete. Ele deve ser modificado em varios momentos do minicurso para praticar commits, branches e conflitos.

Para criar seu proprio projeto:

```bash
git init lanchonete-do-commit
cd lanchonete-do-commit
```

## 🗺️ Roteiro da pratica

### 🟢 Nivel 1 - Primeiro commit

Crie o arquivo `cardapio.md`, adicione lanches, commits e bebidas. Depois adicione o arquivo `senha.txt` ao `.gitignore` e crie um `README.md`.

```bash
git status
git add cardapio.md
git commit -m "feat: cria o cardapio inicial"
git log --oneline
```

Checkpoint: o historico deve ter quatro commits e `senha.txt` nao deve aparecer em `git status`.

### 🌿 Nivel 2 - Ramificando

Nunca trabalhe diretamente na `main` para uma nova tarefa.

```bash
git switch -c feature/sucos
git add cardapio.md
git commit -m "feat: adiciona sucos"
git switch main
git merge feature/sucos
```

Crie outras branches para experimentar o fast-forward e o merge commit:

```bash
git log --oneline --graph --all
```

### ☁️ Nivel 3 - GitHub

Crie um repositorio vazio no GitHub com o nome `lanchonete-do-commit` e conecte o projeto local:

```bash
git remote add origin https://github.com/SEU-USUARIO/lanchonete-do-commit.git
git push -u origin main
```

Edite o README no GitHub e traga a alteracao:

```bash
git pull
```

Depois faca um novo commit e envie:

```bash
git push
```

### ⏪ Nivel 4 - Maquina do tempo

Principais comandos de recuperacao:

```bash
git restore arquivo.md
git restore --staged arquivo.md
git commit --amend
git revert HEAD
git stash push -m "wip: trabalho em andamento"
git stash pop
git reflog
```

- `git restore` descarta uma alteracao local;
- `git restore --staged` tira um arquivo do stage;
- `git commit --amend` corrige o ultimo commit antes do push;
- `git revert` desfaz um commit ja publicado criando um novo commit seguro;
- `git stash` guarda alteracoes temporariamente;
- `git reflog` ajuda a encontrar commits perdidos.

### ⚔️ Nivel 5 - Primeiro conflito

Crie uma branch e mude o preco do X-Burguer para R$ 18,00. Na `main`, mude a mesma linha para R$ 13,00 e tente o merge:

```bash
git switch -c feature/novos-precos
# altere o preco e faca o commit
git switch main
# altere a mesma linha e faca o commit
git merge feature/novos-precos
```

Resolva o conflito em cinco passos:

1. Use `git status` para encontrar arquivos em conflito.
2. Abra o arquivo e escolha a versao correta ou combine as duas.
3. Remova `<<<<<<<`, `=======` e `>>>>>>>`.
4. Execute `git add cardapio.md`.
5. Finalize o merge com `git commit`.

Se precisar cancelar antes da resolucao:

```bash
git merge --abort
```

Teste o projeto antes e depois de finalizar o merge.

### 🤝 Nivel 6 - Pull request e review

O GitHub Flow organiza o trabalho em equipe:

1. Criar uma issue.
2. Criar uma branch por tarefa.
3. Fazer commits pequenos.
4. Abrir um pull request.
5. Receber comentarios e realizar ajustes.
6. Aprovar o PR e mesclar na `main`.
7. Atualizar o repositorio local.

Exemplo:

```bash
git switch -c feature/acai
# altere o cardapio e faca commits
git push -u origin feature/acai
```

Na descricao do PR, use `Closes #1` para fechar automaticamente a issue relacionada no merge.

### 👥 Nivel 7 - Conflito em equipe

Quando dois desenvolvedores alteram a mesma linha, use o seguinte fluxo:

1. Os dois fazem commits em suas branches ou na `main`.
2. O primeiro envia o commit com `git push`.
3. O segundo recebe o erro de push rejeitado.
4. O segundo executa `git pull`.
5. Se houver conflito, resolva e faca o push.
6. Os participantes criam branches separadas para o mesmo arquivo.
7. Um PR entra na `main`.
8. O outro atualiza sua branch com `git pull origin main`.
9. O conflito e resolvido e o segundo PR e mesclado.

Nunca use `git push --force` em uma branch compartilhada como a `main`. Para uma branch propria, use com cautela:

```bash
git push --force-with-lease
```

## 💻 Comandos essenciais

### 🧩 Basico

```bash
git status
git add .
git commit -m "tipo: descricao"
git log --oneline --graph --all
```

### 🌲 Branches

```bash
git switch -c nome-da-branch
git switch main
git merge nome-da-branch
git branch -d nome-da-branch
```

### 🌐 Remoto

```bash
git clone URL
git pull
git push
git push -u origin nome-da-branch
git remote -v
```

## ✍️ Mensagens de commit

Use Conventional Commits:

| Tipo | Uso |
| --- | --- |
| `feat` | nova funcionalidade |
| `fix` | correcao |
| `docs` | documentacao |
| `refactor` | reorganizacao sem mudar comportamento |
| `test` | testes |
| `chore` | manutencao |

Exemplos:

```text
feat: adiciona sucos ao cardapio
fix: corrige preco do X-Burguer
docs: explica instalacao no README
```

## 🚫 Arquivo gitignore

Nunca envie senhas, tokens ou arquivos `.env`.

```gitignore
node_modules/
.venv/
.env
__pycache__/
*.log
senha.txt
```

Se um arquivo sensivel ja foi enviado:

```bash
git rm --cached arquivo
```

Adicione o arquivo ao `.gitignore` e troque imediatamente a senha ou o token, pois ele pode continuar no historico.

## 📚 Recursos

- [Documentacao oficial do Git](https://git-scm.com/doc)
- [Livro Pro Git em portugues](https://git-scm.com/book/pt-br/v2)
- [Git Branching interativo](https://learngitbranching.js.org/)
- [Cursos praticos do GitHub](https://skills.github.com/)
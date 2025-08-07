# 📁 Inicialização de Repositório

### `git init`
Inicializa um novo repositório Git local no diretório atual.

```bash
git init
```

---

# 🔗 Clonar Repositório

### `git clone <url>`
Clona um repositório remoto para sua máquina local.

```bash
git clone https://github.com/usuario/repositorio.git
```

---

# 🔍 Status e Log

### `git status`
Mostra o estado atual do diretório de trabalho e da staging area.

```bash
git status
```

### `git log`
Exibe o histórico de commits.

```bash
git log
```

---

# 🔄 Atualizar Repositório

### `git pull`
Busca e integra (merge) as alterações do repositório remoto para o local.

```bash
git pull origin nome-da-branch
```

---

# 📤 Enviar Alterações

### `git push`
Envia commits do repositório local para o remoto.

```bash
git push origin nome-da-branch
```

---

# ➕ Adicionar Arquivos

### `git add <arquivo>`
Adiciona um arquivo específico à staging area.

```bash
git add index.html
```

### `git add .`
Adiciona **todos os arquivos modificados** à staging area.

```bash
git add .
```

---

## 💬 Commitar Alterações

### `git commit -m "mensagem"`
Registra as alterações adicionadas com uma mensagem descritiva.

```bash
git commit -m "feat: adiciona funcionalidade de login"
```

---

# 🌿 Trabalhando com Branches

### `git branch`
Lista todas as branches locais.

```bash
git branch
```

### `git checkout <nome-da-branch>`
Muda para uma branch existente.

```bash
git checkout develop
```

### `git checkout -b <nome-da-branch>`
Cria e muda para uma nova branch.

```bash
git checkout -b feature/nova-funcionalidade
```

### `git merge <nome-da-branch>`
Faz merge da branch especificada na branch atual.

```bash
git merge feature/nova-funcionalidade
```

---

# 🔄 Sincronizar com a Base

### `git fetch`
Busca todas as atualizações do repositório remoto sem fazer merge.

```bash
git fetch
```

---

# 🧹 Remover Arquivos e Branches

### `git rm <arquivo>`
Remove um arquivo do Git e do diretório local.

```bash
git rm arquivo.txt
```

### `git branch -d <nome-da-branch>`
Deleta uma branch local.

```bash
git branch -d feature/antiga
```

---

# ⚠️ Desfazer Alterações

### `git restore <arquivo>`
Descarta modificações no arquivo (volta ao último commit).

```bash
git restore app.js
```

### `git reset --soft HEAD~1`
Remove o último commit, mas mantém as alterações no stage.

```bash
git reset --soft HEAD~1
```

### `git reset --hard HEAD~1`
Remove o último commit e apaga todas as alterações.

```bash
git reset --hard HEAD~1
```

---

# ✅ Verificação Final

- Use `git status` com frequência.
- Faça commits pequenos e frequentes.
- Dê nomes claros para branches e mensagens de commit.
- Mantenha sua branch atualizada com `git pull`.

---

🧠 **Dica final:** Sempre revise suas alterações antes de dar push usando `git diff` ou `git status`.


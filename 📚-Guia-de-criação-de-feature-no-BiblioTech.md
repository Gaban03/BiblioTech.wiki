
# 📌 Estrutura de Branches

* `main`: versão de produção.
* `develop`: versão em desenvolvimento, base para novas features.
* `feature/*`: branch para desenvolvimento de novas funcionalidades.

> ⚠️ Nunca desenvolva direto nas branches `main` ou `develop`.  
> Sempre crie uma nova branch a partir da `develop`.

---

# 🚀 Criando uma Feature

## 1. Acesse o seu terminal e vá até o diretório do projeto

Se ainda não clonou o projeto:

```bash
git clone https://github.com/seu-usuario/BiblioTech.git
cd BiblioTech
```

## 2. Garanta que você está na branch `develop`

```bash
git checkout develop
```

## 3. Atualize a branch `develop` com as últimas alterações do repositório remoto

```bash
git pull origin develop
```

Isso garante que sua branch de feature será criada a partir do código mais atualizado.

## 4. Crie uma nova branch de feature com um nome descritivo

Use a convenção `feature/nome-da-feature`. Exemplos:

- `feature/login-usuario`
- `feature/adicionar-livro`
- `feature/pesquisa-avancada`

Criação da branch:

```bash
git checkout -b feature/login-usuario
```

Agora você está em uma nova branch, criada com base no conteúdo da `develop`.

## 5. Faça suas alterações normalmente no código

Implemente a funcionalidade conforme necessário.

---

# 💾 Salvando Progresso

## 6. Adicione os arquivos modificados para commit

```bash
git add .
```

## 7. Faça um commit com uma mensagem descritiva

Use o padrão de mensagens:

- `feat`: para novas funcionalidades
- `fix`: para correções
- `refactor`: para melhorias no código (sem alterar comportamento)
- `docs`: para mudanças de documentação
- `chore`: para tarefas auxiliares

Exemplo:

```bash
git commit -m "feat: implementa tela de login com validação de email"
```

---

# ☁️ Subindo Feature para o GitHub

## 8. Envie sua branch para o repositório remoto

```bash
git push origin feature/login-usuario
```

---

# 📥 Criando um Pull Request para a `develop`

## 9. Acesse o repositório no GitHub

1. Vá para a aba **"Pull requests"**  
2. Clique em **"New Pull Request"**  
3. Configure da seguinte forma:
   - **Base branch:** `develop`
   - **Compare:** `feature/nome-da-feature`

## 10. Preencha o título e a descrição do PR

**Título do PR:**  
Use o mesmo padrão do commit. Exemplo:

```
feat: tela de login com validação
```

**Descrição do PR:**

- O que foi implementado?
- Tem dependências?
- Algum ponto de atenção para revisão?

## 11. Aguarde revisão (se aplicável)

Garanta que alguém revise o PR (ou revise com atenção, se for você mesmo).  
Só faça o merge após a aprovação.

## 12. Faça o merge da feature na develop

> ⚠️ Sempre use **"Squash and merge"**  
> Isso limpa o histórico e junta todos os commits da feature em um só.

---

# 🔁 Mantendo Feature Atualizada

Se alguém já fez merge em `develop` enquanto você trabalhava na sua feature:

## 13. Atualize sua branch local `develop`

```bash
git checkout develop
git pull origin develop
```

## 14. Volte para sua branch de feature e mescle a `develop` nela

```bash
git checkout feature/login-usuario
git merge develop
```

Resolva conflitos se houver e finalize com:

```bash
git add .
git commit -m "chore: merge develop into feature/login-usuario"
```

---

# 🧹 Finalizando

## 15. Após merge, delete a branch de feature

**Localmente:**

```bash
git branch -d feature/login-usuario
```

**No GitHub:**

Clique no botão "Delete branch" após o merge.

---

# 🧠 Boas Práticas

- Nomeie as branches com clareza e em `kebab-case`
- Commits devem ser pequenos, claros e frequentes
- Siga o padrão de mensagens (`feat`, `fix`, `docs`, etc.)
- Evite `push -f` (force push), a menos que absolutamente necessário
- Sempre atualize sua branch antes de abrir um PR
- Teste localmente antes de abrir um Pull Request

---

📎 Este documento é um guia para manter o fluxo de trabalho organizado no repositório **BiblioTech**.

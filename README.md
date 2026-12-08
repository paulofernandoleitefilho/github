# 🚀 Git & GitHub Interativo — Guia Prático

> Aplicativo web educacional autocontido para aprender, testar e visualizar o fluxo de comandos Git e colaboração no GitHub em tempo real.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Zero Dependências](https://img.shields.io/badge/Depend%C3%AAncias-Zero-16a34a?style=flat-square)

---

## 📋 Sobre o Projeto

O **Git & GitHub Interativo** é uma ferramenta de estudo prático baseada no *Resumo Git* e nos fluxos colaborativos do livro *GitHub Essentials*. Ele permite que estudantes e desenvolvedores executem comandos Git em um ambiente seguro e observem, visualmente, como cada operação movimenta arquivos e commits entre as **4 áreas fundamentais do Git**.

Por ser desenvolvido em **arquivo único (`index.html`)** sem dependências externas, pode ser executado instantaneamente em qualquer navegador ou hospedado diretamente no **GitHub Pages**.

---

## ✨ Funcionalidades Principais

* **Visualização das 4 Zonas do Git em Tempo Real:**
  1. **Working Directory:** Arquivos modificados localmente.
  2. **Staging Area (Fila):** Arquivos preparados para o próximo commit.
  3. **Local Repository:** Histórico de commits, branches e tags locais (`HEAD`).
  4. **Remote (`origin`):** Sincronização com o servidor remoto no GitHub.
* **Três Modos de Navegação:**
  * **▶ Simulador Interativo:** Guiado por tópicos, com explicações de *quando usar*, blocos de sintaxe, atalhos clicáveis e terminal simulado.
  * **☰ Tabela Geral (Cola Rápida):** Referência unificada de todos os comandos e flags com filtro de busca instantânea.
  * **>_ Terminal Livre com Aliases:** Ambiente aberto para combinar comandos e testar atalhos globais configurados no `~/.gitconfig` (`git st`, `git cm`, `git ck`, `git ps`, `git pl`, `git br`).
* **Simulação de Fluxos do GitHub:**
  * Criação de branches (`git checkout -b`), tags anotadas (`git tag -a`) e envio para o remoto (`git push --tags`).
  * Reconhecimento automático de palavras-chave de fechamento de Issues em mensagens de commit (ex.: `Closes #2`, `Fixes #1`, `Resolves #3`).
* **Interface Moderna e Responsiva:**
  * Alternância entre **Modo Claro e Modo Escuro** (`◐ Tema`).
  * Botão **Resetar Repositório** (`⟲`) para restaurar o cenário inicial a qualquer momento.
  * Layout adaptável para desktop, tablets e dispositivos móveis.

---

## 📚 Tópicos Abordados

| Categoria | Tópico | Principais Comandos Cobertos |
| :--- | :--- | :--- |
| **Fundamentos do Git** | **Inicializando** | `git init`, `git init <projeto>` |
| **Fundamentos do Git** | **Visualizar modificações** | `git status`, `git diff`, `git log --graph`, `git shortlog -sn`, `git show` |
| **Fundamentos do Git** | **Adicionando e commit** | `git add .`, `git add <arquivo>`, `git commit -m`, `git commit -am` |
| **Fundamentos do Git** | **Trabalhando com remoto** | `git remote add origin`, `git branch -a`, `git checkout -b`, `git push`, `git tag -a` |
| **Fundamentos do Git** | **Desfazendo coisas** | `git checkout <arquivo>`, `git reset HEAD`, `git reset --soft/--mixed/--hard`, `git revert`, `git rm --cached` |
| **Fundamentos do Git** | **Alterando configurações** | `git config --global user.name/email`, `git config --global alias.*`, `git config --list` |
| **Colaboração (GitHub)** | **Pull Requests & Issues** | Fluxo de branches para PR, `Closes #N` / `Fixes #N` / `Resolves #N`, GitHub Pages |

---

## 🚀 Como Executar

### Opção 1: Execução Local
Não há necessidade de instalar Node.js, pacotes ou servidores locais:

1. Clone este repositório:
   ```bash
   git clone https://github.com/seu-usuario/seu-repositorio.git
   ```
2. Acesse a pasta do projeto e abra o arquivo `index.html` diretamente no seu navegador favorito.

### Opção 2: Hospedagem via GitHub Pages
1. Envie o arquivo `index.html` para a branch principal (`main` ou `master`) do seu repositório no GitHub.
2. Acesse **Settings > Pages** no repositório.
3. Em **Build and deployment**, selecione a branch desejada e salve. O guia estará acessível online via `https://<seu-usuario>.github.io/<seu-repositorio>/`.

---

## 🛠️ Estrutura do Projeto

```text
├── index.html   # Aplicação completa (HTML5 semântico, CSS com variáveis de tema e motor JS de simulação)
└── README.md    # Documentação do projeto
```

---

## 📖 Referências

* **Resumo Git** — Guia rápido de comandos essenciais de controle de versão.
* **GitHub Essentials** (*Achilleas Pipinellis*) — Fluxos de trabalho colaborativos, Issues, Pull Requests, Releases e GitHub Pages.

# 🏥 Cadastro de Pacientes - SUS

Aplicação web de página única (HTML + CSS + JavaScript puro) para cadastro de pacientes do **Sistema Único de Saúde (SUS)**. O usuário informa o número do **Cartão SUS** e o **nome do paciente**, visualiza os registros em uma tabela, remove linhas e gera um **JSON** com todos os pacientes cadastrados, exibido em um elemento `<textarea>`.

> Projeto desenvolvido para a **Prova 2 – Desenvolvimento de Aplicações Web** (Pergunta 1 – 25 pts).

---

## 📋 Sumário

1. [Enunciado](#-enunciado)
2. [Funcionalidades](#-funcionalidades)
3. [Tecnologias](#-tecnologias)
4. [Estrutura do projeto](#-estrutura-do-projeto)
5. [Como executar](#-como-executar)
6. [Como usar](#-como-usar)
7. [Regras de validação](#-regras-de-validação)
8. [Formato do JSON gerado](#-formato-do-json-gerado)
9. [Arquitetura e decisões técnicas](#-arquitetura-e-decisões-técnicas)
10. [Mapeamento com os critérios de avaliação](#-mapeamento-com-os-critérios-de-avaliação)
11. [Fluxo de trabalho Git](#-fluxo-de-trabalho-git)
12. [Possíveis melhorias](#-possíveis-melhorias)

---

## 📝 Enunciado

Utilizando HTML, CSS e JavaScript, implementar uma página que atenda aos requisitos:

- O usuário deve ser capaz de informar o número do cartão SUS e o nome do paciente do Sistema Único de Saúde.
- Ao clicar no botão **"Adicionar"**, é preciso inserir os dados digitados em uma tabela.
- Cada linha da tabela deve ter um botão **"Remover"** que permita a exclusão da linha.
- Um botão de nome **"Gerar JSON"** deve ser disponibilizado. Quando clicado, é preciso gerar um JSON contendo todos os pacientes cadastrados.
- O JSON gerado deve ser apresentado na tela por meio de um elemento `<TEXTAREA>`.

**Critérios de avaliação:** adição dos dados na tabela (15 pts), remoção de dados da tabela (5 pts), geração do JSON (5 pts).

**Forma de entrega:** um **único** arquivo `.html` contendo todos os códigos implementados.

---

## ✨ Funcionalidades

| Funcionalidade | Descrição |
| --- | --- |
| Cadastro | Formulário com campos *Cartão SUS* e *Nome do paciente* e botão **Adicionar**. |
| Tabela dinâmica | Os dados são inseridos como novas linhas, com estado vazio ("Nenhum paciente cadastrado") e contador de registros. |
| Remoção | Cada linha possui um botão **Remover** que a exclui imediatamente. |
| Geração de JSON | O botão **Gerar JSON** serializa todos os pacientes da tabela e exibe o resultado em um `<textarea>`. |
| Validação | Campos obrigatórios, Cartão SUS com 15 dígitos numéricos e bloqueio de duplicidade. |
| Feedback | Mensagens de erro e de sucesso exibidas abaixo do formulário. |
| Responsivo | Layout se adapta a telas pequenas (mobile). |

---

## 🛠 Tecnologias

- **HTML5** – estrutura semântica.
- **CSS3** – variáveis CSS, Grid, Flexbox e *media queries*.
- **JavaScript (ES5+, vanilla)** – manipulação do DOM, sem frameworks ou dependências externas.

---

## 📁 Estrutura do projeto

```
.
├── index.html   # Aplicação completa (HTML + CSS + JS em um único arquivo)
└── README.md    # Documentação do projeto
```

A entrega em **arquivo único** atende ao requisito do enunciado: todo o CSS está em `<style>` e todo o JavaScript em `<script>` dentro do próprio `index.html`.

---

## 🚀 Como executar

Não há instalação, *build* nem servidor necessários.

```bash
# 1. Clone o repositório
git clone https://github.com/WagnerxOliveira/projeto-prova-2-dev-app-web.git

# 2. Entre na pasta
cd projeto-prova-2-dev-app-web

# 3. Abra o arquivo no navegador (ou dê duplo clique em index.html)
start index.html        # Windows
open index.html         # macOS
xdg-open index.html     # Linux
```

---

## 🧭 Como usar

1. Digite o **Cartão SUS** (15 dígitos) e o **nome** do paciente.
2. Clique em **Adicionar** (ou pressione `Enter`): o paciente aparece na tabela.
3. Para excluir um registro, clique em **Remover** na linha correspondente.
4. Clique em **Gerar JSON** para ver, na área de texto, o JSON com todos os pacientes atualmente na tabela.

---

## ✅ Regras de validação

- Ambos os campos são **obrigatórios**.
- O **Cartão SUS** aceita apenas dígitos (caracteres não numéricos são removidos durante a digitação) e deve ter **exatamente 15 dígitos**.
- Não é permitido cadastrar **dois pacientes com o mesmo Cartão SUS**.
- Espaços repetidos/extremos no nome são normalizados.

---

## 📦 Formato do JSON gerado

O JSON é um *array* de objetos, indentado com 2 espaços:

```json
[
  {
    "cartaoSus": "898001234567890",
    "nome": "Maria da Silva"
  },
  {
    "cartaoSus": "700501234567891",
    "nome": "João Pereira"
  }
]
```

Sem pacientes na tabela, o resultado é `[]`.

---

## 🏗 Arquitetura e decisões técnicas

- **Fonte única da verdade no DOM:** a tabela é a própria base de dados em memória; o JSON é gerado lendo as linhas atuais. Isso garante que remoções sejam sempre refletidas no JSON, sem estado duplicado para sincronizar.
- **Segurança (XSS):** os dados são inseridos com `textContent` e `createElement`, nunca com `innerHTML`, evitando injeção de HTML/JS por meio dos campos digitados.
- **Encapsulamento:** o script roda em uma IIFE em modo estrito (`"use strict"`), sem poluir o escopo global.
- **Separação de responsabilidades:** funções pequenas e coesas (`criarLinha`, `atualizarEstado`, `cartaoJaExiste`, `mostrarMensagem`).
- **Acessibilidade:** `label` associado a cada campo, `role="alert"` nas mensagens, foco devolvido ao campo com erro e `inputmode="numeric"` para teclado numérico em dispositivos móveis.
- **Sem dependências:** facilita a entrega em arquivo único e a execução offline.

---

## 🎯 Mapeamento com os critérios de avaliação

| Critério | Pontos | Onde está implementado |
| --- | :---: | --- |
| Adição dos dados na tabela | 15 | Evento `submit` do formulário + `criarLinha()` |
| Remoção de dados da tabela | 5 | Botão **Remover** criado em `criarLinha()` (`tr.remove()`) |
| Geração do JSON | 5 | Evento `click` de `#btn-gerar-json` + `JSON.stringify` exibido em `<textarea id="saida-json">` |

---

## 🌿 Fluxo de trabalho Git

O desenvolvimento seguiu um fluxo baseado em *feature branches*, com *Pull Request* e merge na `main`:

- `main` – branch estável.
- `feature/cadastro-pacientes-sus` – implementação da aplicação, integrada via Pull Request.
- Mensagens de commit seguem o padrão [Conventional Commits](https://www.conventionalcommits.org/pt-br/).

---

## 🔮 Possíveis melhorias

- Validação do dígito verificador do Cartão SUS.
- Persistência em `localStorage`.
- Botão para copiar/baixar o JSON.
- Edição de registros e ordenação/filtro da tabela.
- Testes automatizados (Jest + Testing Library).

---

## 👤 Autor

**Wagner Oliveira** – [@WagnerxOliveira](https://github.com/WagnerxOliveira)

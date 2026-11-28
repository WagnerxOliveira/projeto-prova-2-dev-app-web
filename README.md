# 🏥 Cadastro de Pacientes SUS

Aplicação web de página única (HTML + CSS + JavaScript puro, sem dependências) para cadastro de pacientes do **Sistema Único de Saúde (SUS)**. Registra o **Cartão Nacional de Saúde (CNS / Cartão SUS)** e o **nome do paciente**, com validações fiéis ao formato oficial do CNS (em modo **simulação**), tabela dinâmica, remoção de registros e exportação dos dados em **JSON**.

🌐 **Acesse online:** [https://sus-cadastro-pacientes.vercel.app](https://sus-cadastro-pacientes.vercel.app)

---

## 📋 Sumário

1. [Funcionalidades](#-funcionalidades)
2. [Regras de negócio](#-regras-de-negócio)
3. [Tecnologias](#-tecnologias)
4. [Estrutura do projeto](#-estrutura-do-projeto)
5. [Como executar](#-como-executar)
6. [Como usar](#-como-usar)
7. [Formato do JSON gerado](#-formato-do-json-gerado)
8. [Exemplos de Cartão SUS para teste](#-exemplos-de-cartão-sus-para-teste)
9. [Arquitetura e decisões técnicas](#-arquitetura-e-decisões-técnicas)
10. [Deploy](#-deploy)
11. [Fluxo de trabalho Git](#-fluxo-de-trabalho-git)
12. [Possíveis melhorias](#-possíveis-melhorias)

---

## ✨ Funcionalidades

| Funcionalidade | Descrição |
| --- | --- |
| Cadastro | Formulário com *Cartão SUS* e *Nome completo* e botão **Adicionar**. |
| Máscara de entrada | O CNS é formatado automaticamente como `000 0000 0000 0000`. |
| Tabela dinâmica | Registros inseridos em tabela, com classificação do CNS (Definitivo/Provisório), estado vazio e contador. |
| Remoção | Cada linha possui um botão **Remover**. |
| Geração de JSON | O botão **Gerar JSON** serializa todos os pacientes e exibe o resultado em um `<textarea>`. |
| Validação em tempo real | Mensagens de erro por campo, contador de caracteres do nome e foco automático no campo inválido. |
| Responsivo | Layout adaptado a telas pequenas. |

---

## 📏 Regras de negócio

### Cartão SUS (Cartão Nacional de Saúde – CNS)

| Regra | Detalhe |
| --- | --- |
| Tamanho | Exatamente **15 dígitos numéricos** (a máscara aceita só números e limita a 15). |
| Primeiro dígito | `1` ou `2` → CNS **definitivo**. `7`, `8` ou `9` → CNS **provisório**. Qualquer outro dígito (`0`, `3`, `4`, `5`, `6`) é **inválido**. |
| Simulação | O **dígito verificador não é validado** e nenhuma base oficial (CADSUS/DATASUS) é consultada. Assim, é possível usar números **fictícios** (ex.: `123 1231 2312 3123`). |
| Sequências inválidas | Números com todos os dígitos iguais (ex.: `111111111111111`) são rejeitados. |
| Unicidade | **Não é permitido** cadastrar o mesmo CNS duas vezes. |

### Nome do paciente

| Regra | Detalhe |
| --- | --- |
| Limite de caracteres | **Máximo de 70 caracteres** (limite do nome do usuário no CADSUS) e **mínimo de 5**. |
| Composição | Obrigatório **nome e sobrenome** (ao menos duas palavras). |
| Caracteres permitidos | Letras (inclusive acentuadas e `ç`), espaço, **hífen** e **apóstrofo** (ex.: `João D'Ávila-Neto`). Números e símbolos são bloqueados já na digitação. |
| Letras repetidas | Mais de duas letras idênticas em sequência (ex.: `Aaaa`) são rejeitadas. |
| Normalização | Espaços duplicados ou nas extremidades são removidos antes de salvar. |

---

## 🛠 Tecnologias

- **HTML5** – estrutura semântica e acessível.
- **CSS3** – variáveis CSS, Grid, Flexbox e *media queries*.
- **JavaScript (vanilla)** – manipulação do DOM, validações e serialização JSON, sem frameworks.
- **Vercel** – hospedagem estática.

---

## 📁 Estrutura do projeto

```
.
├── index.html   # Aplicação completa (HTML + CSS + JS em um único arquivo)
├── vercel.json  # Configuração de deploy estático
├── .gitignore
└── README.md
```

---

## 🚀 Como executar

Não há instalação nem *build*.

```bash
git clone https://github.com/WagnerxOliveira/sus-cadastro-pacientes.git
cd sus-cadastro-pacientes

start index.html        # Windows
open index.html         # macOS
xdg-open index.html     # Linux
```

---

## 🧭 Como usar

1. Digite o **Cartão SUS** (15 dígitos) e o **nome completo** do paciente.
2. Clique em **Adicionar** (ou pressione `Enter`): o paciente aparece na tabela.
3. Para excluir um registro, clique em **Remover** na linha correspondente.
4. Clique em **Gerar JSON** para ver, na área de texto, o JSON com todos os pacientes atuais.

---

## 📦 Formato do JSON gerado

Array de objetos, indentado com 2 espaços. O CNS é armazenado **somente com dígitos** (sem máscara):

```json
[
  {
    "cartaoSus": "123456789010000",
    "nome": "Maria da Silva"
  },
  {
    "cartaoSus": "898001234567891",
    "nome": "João D'Ávila-Neto"
  }
]
```

Sem pacientes na tabela, o resultado é `[]`.

---

## 🧪 Exemplos de Cartão SUS para teste

Por ser uma simulação, qualquer número de 15 dígitos que respeite as regras acima é aceito:

| Cartão SUS | Tipo |
| --- | --- |
| `123 1231 2312 3123` | Definitivo |
| `234 5678 9012 0004` | Definitivo |
| `898 0012 3456 7891` | Provisório |
| `700 0123 4567 8911` | Provisório |

---

## 🏗 Arquitetura e decisões técnicas

- **Tabela como fonte única da verdade:** o JSON é gerado a partir das linhas atuais, então remoções sempre se refletem no resultado, sem estado duplicado.
- **Segurança (XSS):** dados inseridos via `textContent`/`createElement`, nunca `innerHTML`.
- **Simulação do CNS:** valida formato, tamanho e classificação (definitivo/provisório) sem checar o dígito verificador; o algoritmo oficial pode ser reativado facilmente caso o projeto evolua para uso real.
- **Validação em camadas:** filtro na digitação (máscara e caracteres permitidos), validação ao sair do campo e validação final no envio.
- **Encapsulamento:** script em IIFE com `"use strict"`; funções pequenas e coesas (`validarCns`, `validarNome`, `criarLinha`, ...).
- **Acessibilidade:** `label` por campo, `aria-invalid`, `aria-describedby`, `role="alert"` e `inputmode="numeric"` para teclado numérico em celulares.
- **Zero dependências:** carregamento instantâneo e hospedagem estática simples.

---

## ☁️ Deploy

Publicado na **Vercel** como site estático (sem etapa de build). A configuração está em [`vercel.json`](vercel.json), que também define cabeçalhos básicos de segurança.

```bash
npm i -g vercel
vercel --prod
```

---

## 🌿 Fluxo de trabalho Git

- `main` – branch estável (produção).
- *Feature branches* integradas por **Pull Request**.
- Commits seguem o padrão [Conventional Commits](https://www.conventionalcommits.org/pt-br/).

---

## 🔮 Possíveis melhorias

- Persistência em `localStorage` ou banco de dados.
- Botão para copiar/baixar o JSON.
- Edição de registros, ordenação e filtro da tabela.
- Testes automatizados (Jest + Testing Library).

---

## 👤 Autor

**Wagner Oliveira** – [@WagnerxOliveira](https://github.com/WagnerxOliveira)


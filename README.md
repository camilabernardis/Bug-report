# 🪲 Bug Report & QA Analysis — EBAC Shop
*[Leia em Português](#-relatório-de-bugs-e-análise-de-qa--ebac-shop)*

![Status](https://img.shields.io/badge/Status-Completed-brightgreen)
![Domain](https://img.shields.io/badge/QA-Manual%20Testing-blue)
![Findings](https://img.shields.io/badge/Findings-2%20Bugs%20%7C%202%20Improvements-orange)
![Target](https://img.shields.io/badge/Target-EBAC%20Shop-purple)

Manual QA assessment, defect investigation, and usability improvement report conducted on the **EBAC Shop** testing e-commerce platform as part of **EBAC's Software Quality Engineer** training. The evaluation documents functional defects, visual contrast and internationalization issues, visual evidence, and severity/priority triage.

[![Access Target Application](https://img.shields.io/badge/🌐_Access_Target_Application-8257e5?style=for-the-badge&labelColor=1a1a1a)](http://lojaebac.ebaconline.art.br/)

---

## 📸 Application Preview & Visual Evidence

<p align="center">
  <img src="evidencias/b001-imagens-nao-carregam.png" alt="Evidence B001: Broken product images on Home" width="45%">
  <img src="evidencias/b002-comparacao-nao-funciona.png" alt="Evidence B002: Empty product comparison modal" width="45%">
</p>

<p align="center">
  <img src="evidencias/m001-falta-de-contraste.png" alt="Evidence M001: Low menu hover contrast" width="45%">
  <img src="evidencias/m002-idioma-misturado.png" alt="Evidence M002: Mixed Portuguese and English copy" width="45%">
</p>

> *Captured evidence: B001 (unloaded product images on Home), B002 (product comparison window failing to load selected items), M001 (low hover contrast on navigation menu), and M002 (mixed Portuguese and English text on product pages).*

---

## 📊 QA Assessment Impact & Metrics

- **4 Structured Findings Logged:** Identified **2 functional bugs** (`B001` and `B002`) and **2 UX/localization improvements** (`M001` and `M002`) across storefront navigation and product views.
- **Severity & Priority Triage:** Classified `B002` (product comparison failure) and `M002` (mixed language inconsistency) as **High Priority**, and `B001` and `M001` as **Medium Severity**, enabling clear remediation order.
- **Multi-Approach Coverage:** Combined functional testing, exploratory testing, visual inspection, navigation flow validation, and localization consistency checks.
- **Audit-Ready Evidence Package:** Paired every logged item with contextual location, expected vs. actual behavior, screenshot evidence under `evidencias/`, and EBAC's formal PDF report (`Exercicio_Bug_Report.pdf`).

---

## 🧩 Context & Problem Solved

Web e-commerce storefronts rely on visual merchandising, reliable comparison tools, clear hover feedback, and consistent localization to guide customer decisions smoothly. Broken media assets, empty comparison views, low hover contrast, or mixed languages create friction and erode trust during user journeys.

**The Solution:** Performed an exploratory and functional manual QA evaluation of [EBAC Shop](http://lojaebac.ebaconline.art.br/) (`home` and product detail pages such as *Augusta Pullover Jacket* and *Josie Yoga Jacket*), logging reproducible findings with visual screenshots and compiling the complete report in EBAC's Bug Report PDF format.

---

## ✨ Key Findings & Test Coverage

- 🔴 **B001 — Missing Product Images (Medium Severity | High Priority):** On the *Home* page (*Home 1* option), expected product thumbnails do not load, resulting in missing product photos across the listing.
- 🔴 **B002 — Product Comparison Not Working (High Severity | High Priority):** On the *Augusta Pullover Jacket* page via *Compare*, expected selected items to appear for comparison, but the comparison window opens without loading the selected products.
- 🟡 **M001 — Low Contrast on Hover (Medium Severity | Medium Priority):** On the *Home* page when hovering over the *Home* menu, expected visual highlighting of the active section, but the hovered area blends into the surrounding page layout.
- 🟡 **M002 — Mixed Language / Localization Inconsistency (High Severity | High Priority):** On the *Josie Yoga Jacket* page, expected either Portuguese description or consistent English throughout the site, but interface labels and descriptions mix Portuguese and English without a clear standard.

---

## 🛠️ QA Methodology & Workflow

- **Test Types:** Functional Testing, Exploratory Testing, Visual Testing, Navigation Flow Validation, Localization Consistency Check
- **Defect Documentation:** Structured Bug Report fields (ID, Type, Location, Expected vs. Actual Result, Severity, Priority, Screenshot Evidence)
- **Deliverables:** `README.md`, `Exercicio_Bug_Report.pdf`, and visual evidence assets in `evidencias/`
- **Version Control:** Git and GitHub

---

## 🧠 Technical Challenges Overcome (Troubleshooting)

1. **Distinguishing Functional Bugs from UX/Localization Gaps:** Separating hard functional failures (`B001` broken product imagery and `B002` empty comparison state) from usability and localization improvements (`M001` hover contrast and `M002` mixed Portuguese/English copy) allowed clearer prioritization for stakeholders.
2. **Documenting Transient Visual & State Behaviors:** Capturing clear screenshots and exact locations (`Home` / *Home 1*, *Augusta Pullover Jacket* comparison modal, *Home* menu hover, and *Josie Yoga Jacket* product page) ensured each observation could be verified consistently.
3. **Aligning Findings with EBAC's Bug Report Standard:** Translating exploratory observations into standardized severity, priority, expected vs. actual results, and formal PDF documentation made the findings actionable and easy to review.

---

## 🚀 How to Run Locally

1. Clone the repository:
   ```bash
   git clone https://github.com/camilabernardis/Bug-report.git
   ```

2. Navigate to the project directory:
   ```bash
   cd Bug-report
   ```

3. Open the full PDF report (`Exercicio_Bug_Report.pdf`) and review the evidence screenshots inside the `evidencias/` folder.

---

## 👩‍💻 Author

Developed by **Camila Bernardis** — Systems Analysis and Development Student (FATEC SJC)

---

# 🪲 Relatório de Bugs e Análise de QA — EBAC Shop
*[Read in English](#-bug-report--qa-analysis--ebac-shop)*

![Status](https://img.shields.io/badge/Status-Conclu%C3%ADdo-brightgreen)
![Domain](https://img.shields.io/badge/QA-Testes%20Manuais-blue)
![Findings](https://img.shields.io/badge/Achados-2%20Bugs%20%7C%202%20Melhorias-orange)
![Target](https://img.shields.io/badge/Alvo-EBAC%20Shop-purple)

Análise de QA manual, investigação de falhas e proposta de melhorias de usabilidade realizada no e-commerce de testes **EBAC Shop**, como exercício do curso de **Engenheiro de Qualidade de Software** da EBAC. O trabalho consolida bugs funcionais, problemas de contraste e inconsistência de idioma, evidências visuais e classificação de gravidade e prioridade.

[![Acessar Aplicação Alvo](https://img.shields.io/badge/🌐_Acessar_Aplicação_Alvo-8257e5?style=for-the-badge&labelColor=1a1a1a)](http://lojaebac.ebaconline.art.br/)

---

## 📸 Preview da Aplicação e Evidências

<p align="center">
  <img src="evidencias/b001-imagens-nao-carregam.png" alt="Evidência B001: Imagens de produtos não carregam na Home" width="45%">
  <img src="evidencias/b002-comparacao-nao-funciona.png" alt="Evidência B002: Janela de comparação vazia" width="45%">
</p>

<p align="center">
  <img src="evidencias/m001-falta-de-contraste.png" alt="Evidência M001: Falta de contraste ao passar o mouse no menu" width="45%">
  <img src="evidencias/m002-idioma-misturado.png" alt="Evidência M002: Português e inglês misturados na página" width="45%">
</p>

> *Evidências registradas: B001 (fotos dos produtos não carregam na Home), B002 (comparação de produtos não carrega os itens selecionados), M001 (falta de contraste ao passar o mouse no menu) e M002 (idioma misturado entre português e inglês).*

---

## 📊 Impacto e Métricas da Análise de QA

- **4 Achados Estruturados:** Registro de **2 bugs funcionais** (`B001` e `B002`) e **2 melhorias de UX/idioma** (`M001` e `M002`) nas rotas e páginas avaliadas da loja.
- **Triagem por Gravidade e Prioridade:** Classificação de `B002` (comparação de produtos) e `M002` (idioma misturado) como **Prioridade Alta**, e `B001` e `M001` com **Gravidade Média**, orientando a ordem de correção.
- **Cobertura Multidimensional:** Combinação de testes funcionais, exploratórios, visuais, validação de fluxo de navegação e verificação de consistência de idioma.
- **Evidências Organizadas:** Cada achado conta com localização exata, resultado esperado e real, capturas de tela em `evidencias/` e relatório completo em PDF (`Exercicio_Bug_Report.pdf`).

---

## 🧩 Contexto e Problema Solved

Em um e-commerce, falhas no carregamento de imagens de produtos, ferramentas de comparação inoperantes, baixo contraste em estados de hover ou mistura de idiomas prejudicam a navegação e reduzem a confiança do usuário durante a jornada de compra.

**A Solução:** Execução de testes manuais funcionais e exploratórios na [EBAC Shop](http://lojaebac.ebaconline.art.br/) (página *Home* e páginas de produto como *Augusta Pullover Jacket* e *Josie Yoga Jacket*), documentando cada ocorrência com evidências visuais e consolidando o relatório no modelo de Bug Report da EBAC.

---

## ✨ Principais Achados e Cobertura de Testes

- 🔴 **B001 — Foto do produto não está aparecendo (Gravidade Média | Prioridade Alta):** Na página *Home* (opção *Home 1*), esperava-se a exibição dos produtos com suas respectivas fotos, mas a imagem de nenhum dos produtos carrega.
- 🔴 **B002 — Comparação de produtos não funciona (Gravidade Alta | Prioridade Alta):** Na página do produto *Augusta Pullover Jacket* (opção *Comparar*), esperava-se adicionar e exibir itens para comparação, mas a janela "Comparar produtos" abre sem carregar os produtos selecionados.
- 🟡 **M001 — Falta de contraste no site em si (Gravidade Média | Prioridade Média):** Na página *Home* (menu *Home* ao passar o mouse), esperava-se destacar visualmente a seção ativa, mas a área se camufla com o restante do layout.
- 🟡 **M002 — Linguagem diversa (Gravidade Alta | Prioridade Alta):** Na página do produto *Josie Yoga Jacket*, esperava-se descrição em português ou padronização do site inteiro em inglês, mas há mistura de português e inglês sem padrão.

---

## 🛠️ Metodologia e Workflow de QA

- **Abordagens de Teste:** Teste Funcional, Teste Exploratório, Teste Visual, Validação de Fluxo de Navegação, Verificação de Consistência de Idioma
- **Documentação de Falhas:** Campos estruturados de Bug Report (ID, Tipo, Localização, Resultado Esperado e Real, Gravidade, Prioridade, Evidências)
- **Entregáveis:** `README.md`, `Exercicio_Bug_Report.pdf` e evidências em `evidencias/`
- **Versionamento:** Git e GitHub

---

## 🧠 Desafios Técnicos Superados (Troubleshooting)

1. **Diferenciação entre Bugs Funcionais e Melhorias de UX/Idioma:** Separar falhas de comportamento e carregamento (`B001` e `B002`) de questões de contraste visual e padronização de idioma (`M001` e `M002`) permitiu atribuir gravidade e prioridade com maior clareza.
2. **Registro Preciso de Evidências Visuais:** Mapear exatamente onde cada comportamento ocorre (*Home* / *Home 1*, comparação da *Augusta Pullover Jacket*, hover no menu *Home* e página da *Josie Yoga Jacket*) junto às imagens de evidência garante reprodutibilidade na análise.
3. **Padronização conforme o Modelo da EBAC:** Organizar as observações práticas dentro dos critérios e campos do modelo de Bug Report da EBAC tornou a documentação objetiva e fácil de consultar.

---

## 🚀 Como Executar Localmente

1. Clone o repositório:
   ```bash
   git clone https://github.com/camilabernardis/Bug-report.git
   ```

2. Acesse o diretório:
   ```bash
   cd Bug-report
   ```

3. Abra o relatório completo em PDF (`Exercicio_Bug_Report.pdf`) e confira as evidências na pasta `evidencias/`.

---

## 👩‍💻 Autoria

Desenvolvido por **Camila Bernardis** — Analista e Desenvolvedora de Sistemas (FATEC SJC)

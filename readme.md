# 🎮 Iara Games — Sprint 4

> **Descubra jogos incríveis criados por desenvolvedoras brasileiras.**  
> Da cena indie ao estúdio emergente — ampliando a visibilidade e conectando a cultura gamer nacional.

![Status](https://img.shields.io/badge/status-Sprint%204%20Conclu%C3%ADda-brightgreen)
![Projeto](https://img.shields.io/badge/projeto-Acad%C3%AAmico-blueviolet)
![FIAP](https://img.shields.io/badge/FIAP-Web%20Design-orange)

---

## 📌 Visão Geral & Propósito

A **Iara Games** é uma plataforma digital de distribuição e venda de jogos criada para fortalecer a indústria brasileira de games. O projeto se estrutura em três pilares fundamentais:

* 🔍 **Descobrir:** Facilidade na localização de títulos nacionais com curadoria e controles de busca e filtro.
* 📂 **Organizar:** Navegação clara, intuitiva e acessível para uma experiência fluida.
* 🇧🇷 **Valorizar:** Espaço e reconhecimento para pequenos estúdios e desenvolvedores locais.

---

## 🚀 Evolução do Projeto

### 🟢 Sprint 1 (Bases do Projeto)
* Pesquisa inicial com usuários e análise de concorrentes.
* Definição da identidade visual e estrutura inicial em HTML/CSS.
* Home page estática contendo: *Header, Hero, Sobre o Projeto, Explorar por Gênero, Ofertas Especiais e Destaques*.

### 🔵 Sprint 2 (Aprimoramento & Expansão)
* **Arquitetura & Interfaces:** Criação e aprofundamento das páginas de **Criar Conta** e **Suporte** (Contatos e Gerenciamento de Tickets).
* **Usabilidade & Jornada:** Inclusão de fluxo de compra otimizado (*Comprar Agora*, atalhos de checkout e sugestões no carrinho de forma não intrusiva).
* **Acessibilidade:** Diretrizes aplicadas para leitores de tela, baixo contraste, dislexia, espectro autista e deficiência motora.
* **Mapeamento de Persona:** Definição da persona principal (*Lucas Almeida, 24 anos*) e princípios Heurísticos de Nielsen.

### 🟣 Sprint 3 (Protótipo & Responsividade)
* **Visual:** Home aproximada do protótipo, com nova composição da hero, atmosfera oceânica, profundidades e textos das seções.
* **Catálogo:** Cards de gêneros, destaques e ofertas redimensionados sem perder os jogos e conteúdos já existentes.
* **Responsividade:** Header com menu hamburguer em telas menores, mantendo Loja e Criar conta dentro do menu mobile.
* **Bootstrap:** Utilizado na estrutura responsiva, grid, collapse, dropdowns e ícones; a identidade visual continua nos tokens e CSS customizados.

### 🔴 Sprint 4 (Lean UX & Refinamento do Protótipo)
* **Lean UX Canvas:** Preenchido como objetivo central da sprint, para organizar o entendimento do projeto e orientar as próximas decisões.
* **Análise de interação:** Registramos problemas encontrados no protótipo, como proposta de valor pouco clara na hero, contraste e legibilidade, CTAs pouco explícitos e hierarquia/ordem de conteúdo.
* **Refinamento visual:** Ajustamos alinhamentos e composição da Home, a apresentação dos controles do catálogo e a consistência visual das páginas de login, cadastro e suporte.

---

## 👥 Persona Principal

**Lucas Almeida (24 anos)** — *Estudante e Jogador Frequente*
* **Dores:** Dificuldade para encontrar jogos brasileiros em grandes plataformas, excesso de dados irrelevantes e processos longos de checkout.
* **Necessidades:** Busca por filtros eficientes, informações claras de compatibilidade/preço, avaliações da comunidade e acesso rápido à biblioteca.

---

## 🎨 Identidade Visual & Design System

A interface segue uma estética **Dark Mode** moderna e imersiva voltada ao público gamer.

* **Tipografia:** `Orbitron` (Títulos e elementos futuristas) | `Inter` (Corpo e alta legibilidade).
* **Acessibilidade de Cores:** Analisadas no Adobe Color para alto contraste e diferenciação visual.

### Paleta de Cores

| Aplicação | Token | Hexadecimal |
| :--- | :--- | :--- |
| **Primary** | Destaques e Ações Principais | `#23E067` |
| **Secondary** | Base e Elementos Secundários | `#2E2285` |
| **Tertiary** | Ícones e Áreas de Destaque | `#4738AA` |
| **Background** | Fundo Escuro / Atmosfera Dark | `#141122` |
| **Ofertas / Em Andamento** | Destaque de Ofertas e Status | `#FACC15` |
| **Resolvido** | Status Concluído | `#60A5FA` |

---

## ♿ Compromisso com Acessibilidade (WCAG / W3C)

O projeto priorizou boas práticas de acessibilidade e inclusão digital:
* 👁️ **Baixa Visão / Daltonismo:** Contraste adequado, fontes ampliadas e ausência de dependência exclusiva de cores.
* 🎧 **Leitores de Tela:** Estrutura semântica HTML5 (`header`, `nav`, `main`, `footer`), textos alternativos (`alt`) e links descritivos.
* ⌨️ **Deficiência Motora:** Navegação completa via teclado, áreas de clique ampliadas e estados de foco visíveis.
* 🧠 **Dislexia / TEA:** Tipografia sem serifa, espaçamento adequado, linguagem direta e layout minimamente poluído.

---

## 📂 Arquitetura do Repositório

```text
├── index.html        # Página principal (Home)
├── login.html        # Página de login
├── criar_conta.html  # Página de cadastro
├── suporte.html      # Central de ajuda e tickets
├── Lean UX Canvas V2 - Iara Games.csv  # Problemas de interação identificados
├── assets/
│   ├── estilos/      # Estilos, tokens e páginas específicas
│   └── imagens/      # Imagens e recursos visuais
└── comparacao-prototipo.md
```

## 👀 Como visualizar o protótipo

O protótipo é feito com HTML e CSS, usa Bootstrap via CDN e não precisa de instalação local de dependências nem de etapa de build.

1. Abra a pasta do projeto no VS Code ou no Explorador de Arquivos.
2. Abra `index.html` diretamente no navegador para ver a página inicial e navegar pelas telas.

Como alternativa, inicie um servidor estático na pasta raiz do projeto:

```bash
python -m http.server 8000
```

No Windows, também é possível usar `py -m http.server 8000`. Depois, acesse [http://localhost:8000](http://localhost:8000). Para encerrar o servidor, pressione `Ctrl+C` no terminal.

O protótipo é visual: busca, filtros e alternância de tema não aplicam mudanças, e os formulários não estão conectados a um backend. O menu mobile e o menu da conta usam os componentes JavaScript do Bootstrap. É necessária conexão com a internet para carregar Bootstrap, ícones e fontes hospedados em CDNs.

## 🔗 Links Oficiais do Projeto

* 🐙 **Repositório GitHub:** [Projeto Iara Games](https://github.com/Caioloper/Projeto-Iara-Games)
* 🎥 **Vídeo Pitch da Sprint 2:** [Assista no Google Drive](https://drive.google.com/file/d/10R3C099TxxMpdheAiLgAYgMQeBiT-Erc/view?usp=drivesdk)

---

## 👥 Equipe de Desenvolvimento (FIAP)

| Nome | RM |
| :--- | :--- |
| **Bruna Zamora** | `5755564` |
| **Caio Tavares** | `574532` |
| **Gabriella Frezza** | `575895` |
| **Isabelli Boaro** | `576513` |

---

<p align="center">
  Projeto acadêmico desenvolvido para a disciplina de <strong>Web Design</strong> — <strong>FIAP</strong>
</p>
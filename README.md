<div align="center">
  <img src="logo.svg" alt="Logo Portal Lumina" width="85" height="85" />
  <h1>Portal Lumina</h1>
  <p><strong>Conscientização sobre a Depressão, Empatia e Saúde Mental</strong></p>

  <p>
    <img src="https://img.shields.io/badge/HTML5-Sem%C3%A2ntico-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5" />
    <img src="https://img.shields.io/badge/CSS3-Responsivo%20%26%203D-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3" />
    <img src="https://img.shields.io/badge/JavaScript-Vanilla%20JS-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" />
    <img src="https://img.shields.io/badge/Acessibilidade-WCAG%202.1%20AA-2F855A?style=for-the-badge" alt="WCAG 2.1 AA" />
  </p>

  <p>
    <a href="https://luizfelipeervilha-afk.github.io/portal-lumina/" target="_blank">
      <strong>🌐 Acessar o Site Online (GitHub Pages)</strong>
    </a>
  </p>
</div>

---

> *"Você não está sozinho(a). A depressão tem tratamento e há ajuda disponível."*
> 
> Projeto final desenvolvido para a disciplina de **Desenvolvimento de Interfaces (2/2026)** — **CEUB** (Prof. Dr. Felipe Batista da Silva).

---

## 1. Visão Geral

O **Portal Lumina** é uma aplicação web responsiva desenvolvida com foco em **acessibilidade (WCAG 2.1 AA)**, **usabilidade** e **acolhimento humano**. A plataforma reúne informações baseadas em evidências científicas sobre a depressão, combate o estigma social e conecta usuários a canais gratuitos de apoio psicológico (como o CVV — 188, CAPS e Clínicas-Escola).

---

## 2. Principais Funcionalidades

* **Acessibilidade Nativa:** Alternância instantânea entre **Modo Claro e Modo Escuro** (`[data-theme="dark"]`) com contraste superior a 4.5:1 e controle dinâmico de tamanho da fonte (`A-`, `A`, `A+`).
* **Navegação SPA (Single Page Application):** Transição fluida entre as 5 seções do portal sem recarregamento de página.
* **Carrossel de Acolhimento e Busca Rápida:** Banners rotativos automáticos/manuais e barra de pesquisa por palavras-chave com sugestões clicáveis.
* **Flip Cards 3D (Mitos vs. Verdades):** Cartões interativos que giram no eixo Y para desmistificar frases comuns sobre saúde mental.
* **Mural de Relatos e Cartas de Empatia:** Depoimentos reais, gerador aleatório de mensagens acolhedoras e envio de apoio anônimo.
* **Rede de Apoio e Geolocalização:** Filtro dinâmico por tipo de atendimento (Emergência 24h, SUS/CAPS, Clínicas-Escola) integrado com rotas de pesquisa no Google Maps.
* **Área do Usuário (Diário de Humor):** Modal de autenticação com registro interativo de estado emocional e histórico diário.

---

## 3. Estrutura do Projeto

O código segue o princípio de **separação de responsabilidades** (*Separation of Concerns*), dividindo estrutura, estilo e comportamento:

```text
portal-lumina/
├── index.html    # Estrutura semântica HTML5, atributos ARIA e seções SPA
├── style.css     # Variáveis de tema (WCAG), Grid/Flexbox e animações 3D
├── script.js     # Lógica de navegação, carrossel, filtros, busca e diário
├── logo.svg      # Identidade visual vetorial do Portal Lumina
└── README.md     # Documentação técnica do projeto

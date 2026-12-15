# Martin Alexandre

**Engenheiro de Software Júnior** · arquitetura e back-end · Python, Flask e PostgreSQL

[![Catálogo da loja Bloome, com produtos, preços e carrinho](https://raw.githubusercontent.com/martin-alexandre-707/bloome-catalogo/main/docs/capturas/catalogo.png)](https://bloome-ztzp.onrender.com/)

Loja no ar: [bloome-ztzp.onrender.com](https://bloome-ztzp.onrender.com/) · Código: [bloome-catalogo](https://github.com/martin-alexandre-707/bloome-catalogo)

Sistemas de Informação no CESMAC · atualmente no departamento de TI da SEMGE, em Maceió.

## Três decisões do Bloome

- **O carrinho guarda só o id da variação e a quantidade.** Nome, cor e preço são relidos do banco a cada tela — cookie do visitante não é fonte de verdade. [ADR-027](https://github.com/martin-alexandre-707/bloome-catalogo/blob/main/docs/DECISOES.md#adr-027--carrinho-na-sessão-referência-à-variação-não-cópia-do-produto)
- **O pedido nasce numa transação única.** Pedido, itens e verificação de estoque vão juntos; se qualquer passo falha, rollback e o carrinho continua intacto. [ADR-028](https://github.com/martin-alexandre-707/bloome-catalogo/blob/main/docs/DECISOES.md#adr-028--checkout-do-mvp-login-no-clique-correios-em-breve-pedido-em-transação)
- **Slug do nome na URL no lugar do ID numérico.** `/produtos/cordao-coracao` em vez de `/produtos/42`. [ADR-030](https://github.com/martin-alexandre-707/bloome-catalogo/blob/main/docs/DECISOES.md#adr-030--url-do-produto-slug-do-nome-no-lugar-do-id-numérico)

O registro completo, com contexto e alternativas descartadas, está em [docs/DECISOES.md](https://github.com/martin-alexandre-707/bloome-catalogo/blob/main/docs/DECISOES.md).

## Stack

**Back-end**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![Jinja2](https://img.shields.io/badge/Jinja2-B41717?style=for-the-badge&logo=jinja&logoColor=white)

**Front-end**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)

**Dados**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?style=for-the-badge&logo=postgresql&logoColor=white)

**Ferramentas**

![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![Render](https://img.shields.io/badge/Render-000000?style=for-the-badge&logo=render&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white)

## Outros projetos

**[simulador-orcamento-federal](https://github.com/martin-alexandre-707/simulador-orcamento-federal)** — simulador do orçamento federal com dados da LOA 2026: cenários de corte no gasto público, em React + Vite + Tailwind CSS · [site](https://simulador-orcamento-federal.vercel.app/)

## Contato

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/martin-alexandre-724451409/)
[![Email](https://img.shields.io/badge/Email-0078D4?style=for-the-badge&logo=microsoftoutlook&logoColor=white)](mailto:martinalexandre@outlook.com)

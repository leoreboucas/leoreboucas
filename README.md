# Leonardo Rebouças

Desenvolvedor full stack em Vitória da Conquista, BA. Faço a API, o sistema web e o app mobile do mesmo produto: Java/Spring Boot ou Node.js no servidor, React na web e React Native com Expo no celular. Nos projetos mais recentes também integro LLMs por MCP.

O que eu faço melhor é lidar com regra de negócio. Gosto de sentar com quem opera, entender como o processo funciona de verdade (às vezes numa planilha, às vezes num caderno) e transformar isso em sistema que não quebra no caso que ninguém escreveu.

Site: [leoreboucas.github.io](https://leoreboucas.github.io)

## Experiência

### OrdIn, na Tria Cosméticos
*Desenvolvedor full stack, 2026 até hoje*

Sistema de gestão da fábrica. Acompanha a produção desde a chegada da matéria-prima até o produto acabado e a venda: estoque de matéria-prima, embalagem e produto acabado, ordens de produção, rastreabilidade de lote, clientes, fornecedores e relatórios. Trabalho na API em Java/Spring Boot e no sistema web em React.

### Mercent, na Comercial Almeida
*Desenvolvimento de ponta a ponta, 2026 até hoje*

App white-label de vendas para pequenas lojas, em uso na Comercial Almeida, distribuidora varejista de doces. A venda é feita no balcão pela leitura do código de barras, e cada loja usa o app com o próprio nome, logo e cores. React Native com Expo e TypeScript.

Os dois produtos têm código fechado.

## Regras de negócio que já resolvi

| Situação | Como ficou no sistema | Onde |
|---|---|---|
| Dois caixas vendem as últimas unidades de um lote ao mesmo tempo | A saída trava os lotes no banco e o sistema escolhe sozinho o lote que vence primeiro | [lotrack-api](https://github.com/leoreboucas/lotrack-api) |
| Alguém lançou a quantidade errada no estoque | Movimentação não se edita nem se apaga (o banco bloqueia). A correção entra como ajuste | [lotrack-api](https://github.com/leoreboucas/lotrack-api) |
| O fornecedor mudou o preço depois que o dia já foi lançado | Cada item guarda uma cópia do custo daquele momento, e o histórico não muda sozinho | [caixa-do-dia](https://github.com/leoreboucas/caixa-do-dia) |
| O dono fecha o caixa na manhã seguinte | A tela abre no dia de ontem e as datas seguem o fuso local | [caixa-do-dia](https://github.com/leoreboucas/caixa-do-dia) |
| Produto desativado volta com o mesmo código de barras | O cadastro antigo é reativado, sem duplicar e sem perder a auditoria | [lotrack-api](https://github.com/leoreboucas/lotrack-api) |
| Um pedido tenta pular etapa de entrega | Cada mudança de status é validada contra o fluxo e contra quem está pedindo | [logistic-api](https://github.com/leoreboucas/logistic-api) |
| O aluno pergunta direto ao tutor quem é o culpado | O modelo usa a solução só para avaliar, e a resposta passa por um filtro antes da tela | [detetive-mentor](https://github.com/leoreboucas/detetive-mentor) |

## Projetos pessoais

| Projeto | Do que se trata | Stack |
|---|---|---|
| [lotrack-api](https://github.com/leoreboucas/lotrack-api) e [lotrack-web](https://github.com/leoreboucas/lotrack-web) | Estoque por lote com saída pelo vencimento, movimentação imutável, auditoria e recibo em PDF | Java, Spring Boot, PostgreSQL, Redis, React |
| [caixa-do-dia](https://github.com/leoreboucas/caixa-do-dia) | App offline para fechar o caixa de um pequeno comércio, com backup no Google Drive | React Native, Expo, SQLite |
| [logistic-api](https://github.com/leoreboucas/logistic-api) | Rastreamento de entregas de uma transportadora, do pedido à entrega final | Java, Spring Boot, PostgreSQL, Docker |
| [logistic-messaging](https://github.com/leoreboucas/logistic-messaging) | Chat em tempo real entre cliente, entregador e empresa, integrado à logistic-api | Java, Spring Boot, WebSocket |
| [detetive-mentor](https://github.com/leoreboucas/detetive-mentor) | Tutor com LLM que guia o aluno num caso de mistério sem entregar a solução | Python, Gemini, MCP |
| [anchor-mcp](https://github.com/leoreboucas/anchor-mcp) | Indicadores de pesquisa interna servidos por serviços REST e servidores MCP | Python, PostgreSQL, Docker |
| [daily-report-flow](https://github.com/leoreboucas/daily-report-flow) | Controle de caixa diário na web, [no ar aqui](https://dailyreportflow.netlify.app) | React, Node.js, Firebase |
| [personal-finance-api](https://github.com/leoreboucas/personal-finance-api) | Finanças pessoais com exclusão reversível e Swagger | Node.js, Express, PostgreSQL |

## Como eu trabalho

- **Primeiro o processo, depois a tela.** Antes de codar, entendo como a operação acontece hoje.
- **A regra mora no servidor.** Validação, cálculo e permissão ficam na API.
- **Histórico não se apaga.** Estoque e caixa viram registro permanente, e erro se corrige com ajuste.
- **Teste onde a regra está.** Testes ao lado do código e testes de serviço contra banco real quando dá.
- **Sobe com um comando.** Docker Compose e `.env.example` em todo projeto com backend.

## Ferramentas

- **Linguagens:** TypeScript, Java, JavaScript, Python
- **Backend:** Spring Boot, Node.js, Express, REST, JWT, WebSocket
- **Web:** React, Vite, Refine, Tailwind, shadcn/ui, Material UI
- **Mobile:** React Native, Expo, SQLite, Drizzle
- **IA:** Gemini, MCP, ChromaDB
- **Dados:** PostgreSQL, MySQL, MongoDB, Redis
- **Testes:** JUnit, Mockito, Testcontainers, Jest, Vitest
- **Infra:** Docker, Docker Compose, Nginx, Flyway, EAS Build

## Formação

- Pós-graduação em Desenvolvimento Web, IFBA (em curso)
- Análise e Desenvolvimento de Sistemas, Estácio (2025)

## Contato

[LinkedIn](https://linkedin.com/in/leoreboucas) | [leonardoralmeida@hotmail.com](mailto:leonardoralmeida@hotmail.com) | [Site](https://leoreboucas.github.io)

# 1 - Introdução

## 1.1 - Descrição Geral do Sistema

O "Gestor Financeiro Pessoal" é uma aplicação web desenvolvida para auxiliar usuários no controle de suas finanças pessoais. O sistema permite o registro detalhado de receitas e despesas, a categorização dinâmica de cada transação e a visualização inteligente dos dados através de um dashboard interativo.

As principais funcionalidades da aplicação incluem:

* **Autenticação Segura:** Os usuários podem se cadastrar e fazer login em contas pessoais, garantindo que seus dados financeiros sejam privados e seguros.
* **CRUD Completo de Transações:** É possível criar, visualizar, editar e excluir transações financeiras (receitas ou despesas) de forma intuitiva.
* **Categorização Dinâmica:** As transações são associadas a categorias, que por sua vez são separadas por tipo (receita ou despesa), permitindo uma organização clara e eficiente.
* **Dashboard Visual:** A página principal exibe um gráfico de pizza que resume os gastos por categoria, oferecendo ao usuário um insight rápido sobre seus principais focos de despesa.
* **Interface Reativa:** A aplicação foi construída como uma Single Page Application (SPA), onde a interface se atualiza em tempo real, sem a necessidade de recarregar a página, proporcionando uma experiência de usuário fluida e moderna.

---

## 1.2 - Motivação

A escolha de desenvolver um gestor financeiro pessoal foi motivada por três fatores principais:

1.  **Relevância e Utilidade Prática:** O controle financeiro é um desafio comum e de grande relevância no cotidiano. Desenvolver uma ferramenta que soluciona um problema real e tangível serve como uma grande fonte de motivação e permite a criação de funcionalidades com valor claro e imediato para o usuário.

2.  **Adequação à Metodologia SCRUM:** A natureza de um sistema financeiro é inerentemente modular, o que o torna um candidato ideal para o desenvolvimento iterativo e incremental proposto pelo SCRUM. Funcionalidades como "cadastro de usuário", "registro de transação" e "visualização de gráfico" podem ser facilmente encapsuladas em Histórias de Usuário e entregues em Sprints curtas, permitindo a demonstração de progresso contínuo.

3.  **Oportunidade de Aprendizado Full-Stack:** O projeto exigiu a integração de tecnologias de frontend e backend, proporcionando uma experiência de aprendizado completa. A necessidade de construir uma API REST segura com Java e Spring Boot, e consumi-la com uma interface rica e reativa em React.js, cobriu os principais pilares do desenvolvimento web moderno. A complexidade moderada do sistema foi ideal para aprofundar os conhecimentos em arquitetura de software, segurança de APIs e gerenciamento de estado no lado do cliente.
# 3 - Gestão do Projeto

## 3.1 - Metodologia

O desenvolvimento do software seguiu a metodologia ágil **SCRUM**. A escolha se deu por sua natureza iterativa e incremental, que se alinhava perfeitamente com os objetivos do projeto de entregar valor funcional de forma contínua. O SCRUM permitiu uma grande flexibilidade para adaptar o planejamento diante de desafios técnicos não previstos, como a depuração de problemas de ambiente e configuração.

Foram adotados os seguintes elementos do framework:
* **Sprints:** O projeto foi dividido em ciclos curtos de desenvolvimento com objetivos claros.
* **Product Backlog:** Uma lista priorizada de todas as funcionalidades (Histórias de Usuário) que o sistema deveria ter.
* **Sprint Backlog:** Um subconjunto de itens do Product Backlog selecionado para ser desenvolvido em uma Sprint específica.
* **Cerimônias:** Embora adaptadas para um projeto individual, as cerimônias foram conceitualmente seguidas, com momentos de planejamento (início da Sprint), execução e revisão (ao final da Sprint).

---

## 3.2 - Papéis da Equipe

Sendo um projeto desenvolvido individualmente, os papéis do SCRUM (Product Owner, Scrum Master e Desenvolvedor) foram unificados e exercidos pelo mesmo integrante. A adaptação se deu da seguinte forma:
* **Product Owner (PO):** O papel foi exercido no início do projeto, na fase de definição do escopo, priorização do Product Backlog e na criação das Histórias de Usuário.
* **Scrum Master:** O papel foi exercido ao longo de todo o projeto, garantindo que o processo fosse seguido, removendo impedimentos (como os problemas de configuração de ambiente e CORS) e gerenciando o tempo e o cronograma das Sprints.
* **Desenvolvedor:** O papel de execução técnica, responsável por projetar, codificar, testar e entregar o software funcional ao final de cada Sprint.

---

## 3.3 - Números do Projeto

* **Data de Kick-off:** 24 de julho de 2025.
* **Período de Estudo e Planejamento:** De 24/07/2025 a 14/08/2025, período dedicado ao aprofundamento nas tecnologias (Spring Boot, React) e estruturação do projeto.
* **Período de Implementação:** A partir de 15 de agosto de 2025.
* **Total de Sprints:** O trabalho foi organizado em **4 Sprints** principais, gerenciadas através da ferramenta Jira Software.

### Análise Consolidada dos Relatórios Visuais
#### **Análise dos Gráficos Summary, Cumulative Flow Diagram e Burndown**

Para complementar a análise numérica do projeto, os relatórios visuais gerados pelo Jira Software oferecem insights valiosos sobre o progresso geral, o fluxo de trabalho e a saúde do projeto.

---
#### **Relatório de Resumo (Summary)**

O painel de resumo fornece um retrato instantâneo do estado final do projeto, destacando os seguintes pontos:

* **Taxa de Conclusão Elevada:** O principal indicador de sucesso é a conclusão de **46 dos 47 itens de trabalho** planejados, resultando em uma taxa de entrega de **97.8%**. Isso demonstra um alto grau de cumprimento do escopo e eficácia no planejamento e execução.
* **Fluxo de Trabalho Simplificado:** A análise dos tipos de trabalho (100% "Story") e da priorização (100% "Medium") reflete uma abordagem de gestão pragmática e focada, ideal para um projeto solo. A estratégia consistiu em executar sequencialmente um backlog bem definido, em vez de gerenciar subtarefas complexas ou prioridades variáveis, otimizando o fluxo de entrega.
* **Atividade na Reta Final:** Os números de atividades nos últimos dias do projeto (34 itens completados, 22 criados) são consistentes com o encerramento das últimas Sprints, onde o trabalho é finalizado e consolidado.
* **História Pendente:** Referente a possibilidade de filtragem dos gastos e/ou receitas por período específico.
<img width="947" height="612" alt="summary" src="https://github.com/user-attachments/assets/bec1d802-9987-436a-aac0-2e09b4fd6572" />

---

#### **Diagrama de Fluxo Cumulativo (Cumulative Flow Diagram - CFD)**

Este diagrama é fundamental para analisar a qualidade do processo de desenvolvimento ao longo do tempo. Ele mapeia a quantidade de trabalho em cada status ("A Fazer", "Em Andamento", "Concluído").

* **Progresso Contínuo e Visível:** O crescimento constante da área verde ("Done") ao longo do tempo é a representação visual de um projeto que entregou valor de forma incremental e consistente.
* **Work In Progress (WIP) Baixo e Eficiente:** A característica mais notável do gráfico é a faixa azul ("In Progress"), que se manteve extremamente fina durante todo o cronograma. Este é um indicador de um fluxo de trabalho altamente eficiente, onde poucas tarefas eram iniciadas ao mesmo tempo e eram concluídas rapidamente antes de começar as próximas. Isso demonstra foco, ausência de gargalos e um ritmo de desenvolvimento estável e sustentável.
* **Planejamento de Sprints:** Os "degraus" observados na linha superior do gráfico (aumento de itens em "To Do") correspondem visualmente aos momentos de planejamento, onde novos escopos de trabalho foram adicionados ao projeto no início das Sprints.
<img width="1338" height="527" alt="Commulative Flow Diagram" src="https://github.com/user-attachments/assets/f7963eeb-834b-49c8-86c0-4a8734db6f1f" />

---


#### **Relatório Burndown de cada Sprint**

* **Sprint 1 (02/Ago - 04/Ago):** *Estruturação do Projeto.* O gráfico mostra que o planejamento inicial foi de 10 story points, mas o escopo foi redefinido para 5 story points, que foram concluídos dentro do prazo. Esta Sprint inicial focou na definição das histórias e na criação da estrutura básica dos repositórios.
<img width="1343" height="558" alt="burndown_sprint1" src="https://github.com/user-attachments/assets/471437db-8afb-4e97-b4e8-52b44a94a05b" />


* **Sprint 2 (17/Ago - 18/Ago):** *Criação do Backend.* O gráfico mostra uma linha de trabalho remanescente constante, com uma queda abrupta no final. Isso indica que o trabalho foi realizado de forma contínua, mas a "baixa" no Jira foi dada apenas no último dia, concentrando a conclusão das tarefas.
<img width="1326" height="552" alt="burndown_sprint2" src="https://github.com/user-attachments/assets/550cef60-5384-427a-8e63-83311bb290b7" />


* **Sprint 3 (18/Ago - 27/Ago):** *Estrutura de codificação do projeto.* O gráfico exibe um comportamento atípico, com um pico acentuado de trabalho adicionado próximo ao dia 26/Ago. Isso reflete a descoberta de complexidades não previstas ou a adição de novas tarefas técnicas durante a Sprint, um cenário comum em desenvolvimento de software que foi gerenciado para garantir a entrega.
<img width="1335" height="553" alt="burndown_sprint3" src="https://github.com/user-attachments/assets/f7f95947-09f1-4579-8e17-7e9f642d8580" />


* **Sprint 4 (29/Ago - 10/Set):** *Implementação e Documentação.* O gráfico mostra uma linha de trabalho em zero, entretanto foi um erro de computação do Jira. Ressalto que todas as 6 histórias, bem como suas respectivas 25 subtasks foram devidamente cadastradas, acarretadas com os storypoints e concluídas.
<img width="1342" height="548" alt="burndown_sprint4" src="https://github.com/user-attachments/assets/a5a3478b-93b1-448f-abbb-71e9bbd68c28" />

---

## 3.4 - Transbordos (Spillover) e Mudanças de Escopo

Durante o desenvolvimento, ocorreram transbordos de tarefas não planejadas, principalmente de natureza técnica, que consumiram tempo e esforço significativos:
* **Depuração do Ambiente Frontend:** A configuração inicial do projeto React enfrentou problemas com a instalação de dependências (`npm`), exigindo um processo detalhado de depuração.
* **Configuração de CORS:** A comunicação entre o frontend (`localhost:3000`) e o backend (`localhost:8080`) foi inicialmente bloqueada pela política de CORS, exigindo pesquisa e implementação de uma configuração de segurança robusta no Spring Boot.
* **Gerenciamento do Git:** Foi identificado e corrigido um problema de repositório Git aninhado, que impedia o correto versionamento dos arquivos do frontend.

Além disso, o escopo inicial do Pós-MVP incluía a **visualização de gastos por período** e um **módulo de metas financeiras**, que foram conscientemente deixados para versões futuras do projeto para garantir a entrega de um núcleo funcional e polido dentro do prazo.

---

## 3.5 - Backlog Inicial vs. Final

O Product Backlog sofreu alterações ao longo do projeto, demonstrando a flexibilidade do processo ágil.

* **Backlog Inicial (Planejado):**
    * MVP: Cadastro/Login, CRUD de Transações, Lista de Transações.
    * Pós-MVP: Dashboard com Gráfico, Gerenciamento de Categorias pelo Usuário, Logout.

* **Backlog Final (Entregue):**
    * Todas as funcionalidades do MVP.
    * Dashboard com Gráfico reativo.
    * Funcionalidade de Logout.
    * **Mudança 1 (Adição):** Melhoria da UX com categorias dinâmicas (filtradas por tipo) e ordenação automática da lista de transações, funcionalidades não previstas inicialmente mas que agregaram grande valor.
    * **Mudança 2 (Remoção):** A funcionalidade de "Gerenciamento de Categorias pelo Usuário" foi substituída pela estratégia de popular o banco de dados com uma lista completa de categorias ("database seeding"), uma abordagem mais pragmática e eficiente para o escopo do projeto.

A comparação evidencia que o que foi planejado inicialmente foi, em sua maior parte, executado, e as mudanças realizadas foram decisões estratégicas para melhorar o produto final e adequá-lo ao cronograma.
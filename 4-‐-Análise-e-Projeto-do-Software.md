# 4 - Análise e Projeto do Software

Esta seção detalha as decisões de arquitetura, os componentes do sistema e os princípios de engenharia de software que guiaram a construção do Gestor Financeiro Pessoal.

---
## 4.1 - Projeto Arquitetural

A aplicação foi projetada utilizando a **Arquitetura Cliente-Servidor**, um padrão consolidado para aplicações web modernas. A separação clara entre as responsabilidades do cliente (frontend) e do servidor (backend) promoveu a manutenibilidade e a escalabilidade do sistema.

* **Cliente (Frontend):** Construído em **React.js**, é responsável por toda a interface com o usuário (UI) e a experiência do usuário (UX). Opera como uma Single Page Application (SPA).
* **Servidor (Backend):** Construído em **Java com Spring Boot**, é responsável pela lógica de negócios, segurança e persistência dos dados. Ele expõe uma **API RESTful** segura.

Internamente, o backend foi estruturado seguindo o padrão **Arquitetura em 3 Camadas (Layered Architecture)**.

#### Diagrama de Arquitetura Geral
<img width="1300" alt="arquitetura" src="https://github.com/user-attachments/assets/306ade2b-e82c-4fa4-a024-f0c168eaab28" />

---
## 4.2 - Projeto de Componentes

O sistema foi modularizado em componentes (pacotes no backend, pastas no frontend) com responsabilidades bem definidas.

### Componentes do Backend

O backend foi dividido nos seguintes pacotes, seguindo as melhores práticas do Spring Boot:

* `config`: Classes de configuração do Spring.
* `controller`: Controladores REST que definem os endpoints da API.
* `dto`: Data Transfer Objects para modelar os dados que entram e saem da API.
* `model`: Entidades JPA que mapeiam as tabelas do banco de dados.
* `repository`: Interfaces do Spring Data JPA para acesso aos dados.
* `security`: Componentes relacionados à segurança com JWT.
* `service`: Classes que contêm a lógica de negócio.

#### Diagrama de Pacotes do Backend
<img width="1300" alt="diagrama_pacotes_backend" src="https://github.com/user-attachments/assets/a4d48795-0398-4112-a01c-4ef37f4b619c" />


#### Diagrama de Classes do Backend
<img width="1300" alt="diagrama_classes" src="https://github.com/user-attachments/assets/d0a9d604-0ad6-44b5-99cc-e29f18658b03" />


### Componentes do Frontend

O frontend foi estruturado de forma componentizada para promover a reutilização de código e a separação de responsabilidades:

* **`public/`**: Contém os ativos estáticos e o `index.html`, que é o ponto de entrada da aplicação no navegador.
* **`src/`**: Contém todo o código-fonte da aplicação React.
    * **`components/`**: Armazena componentes reutilizáveis que funcionam como "peças de Lego" para construir as telas. Exemplos: `FormularioTransacao.js`, `ListaTransacoes.js`, `GraficoGastos.js`.
    * **`pages/`**: Contém os componentes de "página", que são responsáveis por orquestrar os componentes menores para formar uma tela completa. Exemplos: `LoginPage.js`, `DashboardPage.js`.
    * **`services/`**: Centraliza a lógica de comunicação com a API backend. O arquivo `api.js` configura o Axios e garante que as chamadas para o servidor sejam feitas de um único lugar, facilitando a manutenção.
    * **`App.js`**: Componente raiz que gerencia o roteamento da aplicação, decidindo qual página renderizar com base na URL.
    * **`index.js`**: Arquivo principal que "injeta" a aplicação React no `index.html`.

#### Diagrama de Pacotes do Frontend
<img width="1300" alt="diagrama_frontend" src="https://github.com/user-attachments/assets/cad16584-f2c3-4c40-867e-1924fb1fc844" />

#### Diagrama de Classes do Frontend
<img width="1300" alt="diagrama_classes_frontend" src="https://github.com/user-attachments/assets/926d6dc9-c492-4449-87e4-c8a52a1dc23c" />

---
## 4.3 - Propriedades e Princípios de Projeto

A qualidade do código-fonte foi guiada por princípios de projeto de software estabelecidos.

#### Separação de Responsabilidades (SoC)
O princípio mais fundamental aplicado, visível na clara divisão entre o projeto `frontend` (responsável pela UI) e `backend` (responsável pela lógica e dados). Dentro do backend, a arquitetura em camadas (`controller`, `service`, `repository`) é uma aplicação direta deste princípio, onde cada camada tem uma responsabilidade única.

#### Princípio da Responsabilidade Única (SRP)
Cada classe foi projetada para ter uma única razão para mudar. Por exemplo, a classe `TokenService` foi criada com a única responsabilidade de gerar e validar os tokens de autenticação (JWT). Ela não se mistura com a lógica de negócios de outras partes do sistema, como o cadastro de usuários ou transações.

#### Injeção de Dependência (DI)
Este princípio foi aplicado em toda a aplicação backend com o uso da anotação `@Autowired` do Spring. Em vez de um Controller criar manualmente uma instância de um Service, o framework Spring "injeta" a dependência necessária. Isso reduz o acoplamento entre os componentes e facilita a manutenção e a testabilidade do código.

#### Práticas de Segurança
* **Hashing de Senhas:** Nenhuma senha é guardada em texto puro. No momento do cadastro de um usuário, a senha fornecida é processada por um `PasswordEncoder` (utilizando o algoritmo BCrypt) para gerar um "hash" seguro, que é então armazenado no banco de dados, garantindo a confidencialidade das credenciais.

* **Isolamento de Dados do Usuário:** Para todas as operações críticas (listar, editar, excluir transações), o sistema primeiro identifica o usuário autenticado através do seu token JWT. A lógica de negócio na camada de `Service` então verifica se o dado a ser modificado pertence de fato àquele usuário, comparando os IDs. Isso impede que um usuário acesse ou modifique os dados de outra pessoa.

---
## 4.4 - Métricas do Código-Fonte

A análise de métricas de software é uma ferramenta importante para avaliar a qualidade, a complexidade e a manutenibilidade de um projeto de forma quantitativa e qualitativa.

### Tamanho (Lines of Code - LOC)

A métrica de tamanho foi calculada utilizando a extensão VSCodeCounter, que mede as linhas de código-fonte (SLOC - Source Lines of Code), ignorando comentários e linhas em branco.

* **Backend (Java/Spring):** **634 linhas de código**
<img width="350" alt="contagem_backend" src="https://github.com/user-attachments/assets/e0c015fb-1e2a-4a73-8765-6a4f7f0c866e" />

* **Frontend (React/JS):** **569 linhas de código**
<img width="350" alt="contagem_frontend" src="https://github.com/user-attachments/assets/f013ecaf-3714-4a53-bc8f-07fcf25b83db" />

**Análise:** Os números demonstram um equilíbrio notável entre o backend e o frontend, refletindo uma boa distribuição da lógica de negócio e da lógica de apresentação. O tamanho total contido, para a quantidade de funcionalidades entregues (CRUD completo, autenticação, dashboard), sugere um código enxuto e com baixo "boilerplate", em grande parte devido à eficiência dos frameworks Spring Boot e React.

### Complexidade Ciclomática

A Complexidade Ciclomática mede o número de caminhos lógicos independentes através do código. Um valor baixo indica um código mais simples, mais fácil de testar e manter. Uma análise qualitativa do código-fonte, focada nos métodos de serviço no backend e nos componentes no frontend, revelou uma complexidade consistentemente baixa.

* **Backend:** A grande maioria dos métodos nos `Services` e `Controllers` apresenta uma complexidade entre **1 e 3**. Isso se deve à adoção do Princípio da Responsabilidade Única, onde cada método executa uma tarefa específica e linear, com poucas estruturas condicionais (`if`, `else`). Por exemplo, métodos de CRUD geralmente envolvem buscar um dado, fazer uma única verificação de segurança e chamar o repositório.

* **Frontend:** Nos componentes React, as funções de manipulação de eventos e estado (`handlers`) também se mantiveram em uma faixa de complexidade baixa, geralmente entre **2 e 4**. A complexidade da interface é gerenciada através da componentização (quebrando a UI em pequenas partes) em vez de ser concentrada em uma única função grande e complexa.

**Análise:** A baixa complexidade geral é um forte indicador da qualidade do design do software, tornando-o mais fácil de entender, depurar e estender no futuro.

### Coesão e Acoplamento

* **Descrição:** A alta coesão (elementos dentro de um módulo pertencem uns aos outros) e o baixo acoplamento (módulos são independentes uns dos outros) são características de um bom design.
* **Análise Qualitativa:** O projeto buscou **alta coesão** através da separação em pacotes com responsabilidades únicas no backend (ex: tudo relacionado à segurança no pacote `security`) e pastas com funções claras no frontend (ex: `pages`, `components`, `services`). O **baixo acoplamento** foi alcançado pelo uso intensivo de Injeção de Dependência no Spring e, principalmente, pela comunicação entre frontend e backend via uma API REST bem definida, que serve como um contrato, permitindo que qualquer parte seja alterada ou substituída sem impactar a outra.
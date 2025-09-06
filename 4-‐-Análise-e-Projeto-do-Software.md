# 4 - Análise e Projeto do Software

Esta seção detalha as decisões de arquitetura, os componentes do sistema e os princípios de engenharia de software que guiaram a construção do Gestor Financeiro Pessoal.

---
## 4.1 - Projeto Arquitetural

A aplicação foi projetada utilizando a **Arquitetura Cliente-Servidor**, um padrão consolidado para aplicações web modernas. A separação clara entre as responsabilidades do cliente (frontend) e do servidor (backend) promoveu a manutenibilidade e a escalabilidade do sistema.

* **Cliente (Frontend):** Construído em **React.js**, é responsável por toda a interface com o usuário (UI) e a experiência do usuário (UX). Opera como uma Single Page Application (SPA).
* **Servidor (Backend):** Construído em **Java com Spring Boot**, é responsável pela lógica de negócios, segurança e persistência dos dados. Ele expõe uma **API RESTful** segura.

Internamente, o backend foi estruturado seguindo o padrão **Arquitetura em Camadas (Layered Architecture)**.

#### Diagrama de Arquitetura Geral

<img width="350" alt="Diagrama de Arquitetura Geral" src="https://github.com/user-attachments/assets/c79f6873-62f6-4e29-acde-3368d47e43bd" />

---
## 4.2 - Projeto de Componentes

O sistema foi modularizado em componentes (pacotes no backend, pastas no frontend) com responsabilidades bem definidas.

#### Componentes do Backend

O backend foi dividido nos seguintes pacotes, seguindo as melhores práticas do Spring Boot:

* `config`: Classes de configuração do Spring.
* `controller`: Controladores REST que definem os endpoints da API.
* `dto`: Data Transfer Objects para modelar os dados que entram e saem da API.
* `model`: Entidades JPA que mapeiam as tabelas do banco de dados.
* `repository`: Interfaces do Spring Data JPA para acesso aos dados.
* `security`: Componentes relacionados à segurança com JWT.
* `service`: Classes que contêm a lógica de negócio.

#### Diagrama de Pacotes do Backend

<img width="350" alt="Diagrama de Pacotes do Backend" src="https://github.com/user-attachments/assets/12a5912f-f710-494d-812d-d91f491ca969" />

#### Diagrama de Classes Principais

Este diagrama ilustra o relacionamento entre as principais entidades do domínio do sistema.

<img width="350" alt="Diagrama de Classes Principais" src="https://github.com/user-attachments/assets/65bbdb2c-24d9-44f5-9d43-ecfa3ea8de22" />

---
## 4.4 - Propriedades e Princípios de Projeto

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
## 4.5 - Métricas do Código-Fonte

* **Tamanho:**
    * **Backend (Java/Spring):** [A SER PREENCHIDO COM O NÚMERO DE LINHAS DE CÓDIGO]
    * **Frontend (JS/React):** [A SER PREENCHIDO COM O NÚMERO DE LINHAS DE CÓDIGO]

* **Complexidade Ciclomática:**
    * **Descrição:** Mede o número de caminhos independentes através do código de um programa.
    * **Resultado:** [A SER PREENCHIDO COM O VALOR MÉDIO POR MÉTODO, SE A FERRAMENTA FORNECER]

* **Coesão e Acoplamento:**
    * **Descrição:** Alta coesão e baixo acoplamento são características de um bom design.
    * **Análise Qualitativa:** O projeto buscou alta coesão através da separação em pacotes com responsabilidades únicas e baixo acoplamento pelo uso de Injeção de Dependência e comunicação via API REST.
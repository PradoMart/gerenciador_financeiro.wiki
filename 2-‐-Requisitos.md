# 2 - Requisitos

## 2.1 - Histórias de Usuário

As seguintes Histórias de Usuário foram definidas e implementadas para compor o escopo do projeto:

* **HU01 - Cadastro de Usuário:** Como um novo usuário, eu quero poder me cadastrar na plataforma fornecendo meu nome, email e uma senha, para que eu possa ter uma conta pessoal e segura.
* **HU02 - Login de Usuário:** Como um usuário cadastrado, eu quero poder fazer login com meu email e senha, para que eu possa acessar minhas informações financeiras.
* **HU03 - Logout de Usuário:** Como um usuário logado, eu quero poder sair do sistema (logout), para que eu possa encerrar minha sessão de forma segura.
* **HU04 - Cadastro de Transação:** Como um usuário logado, eu quero poder registrar uma nova transação (receita ou despesa), informando descrição, valor, data, tipo e categoria, para que eu possa manter meu histórico financeiro atualizado.
* **HU05 - Listagem de Transações:** Como um usuário logado, eu quero poder visualizar uma lista de todas as minhas transações, ordenadas da mais recente para a mais antiga, para que eu possa consultar meu histórico.
* **HU06 - Edição de Transação:** Como um usuário logado, eu quero poder editar os detalhes de uma transação existente, para que eu possa corrigir eventuais erros.
* **HU07 - Exclusão de Transação:** Como um usuário logado, eu quero poder excluir uma transação, para que eu possa remover registros incorretos ou duplicados.
* **HU08 - Visualização de Gastos:** Como um usuário logado, eu quero ver um gráfico que resume meus gastos por categoria, para que eu possa entender rapidamente para onde meu dinheiro está indo.

---

## 2.2 - Requisitos Não-Funcionais

* **Segurança:**
    * Todas as senhas de usuário devem ser armazenadas no banco de dados de forma criptografada, utilizando o algoritmo BCrypt.
    * O acesso às informações financeiras (transações) deve ser restrito apenas ao usuário proprietário dos dados. A API deve garantir que um usuário não possa acessar, modificar ou excluir dados de outro.
    * A comunicação entre frontend e backend para rotas protegidas deve ser feita utilizando Tokens JWT (JSON Web Tokens), garantindo uma autenticação stateless.

* **Usabilidade:**
    * A aplicação deve ser uma Single Page Application (SPA), proporcionando uma experiência de usuário fluida, sem recarregamentos de página.
    * O sistema deve fornecer feedback visual imediato para as ações do usuário (ex: a lista de transações e o gráfico devem se atualizar automaticamente após um cadastro, edição ou exclusão).
    * O design da interface, embora minimalista, deve ser intuitivo e de fácil navegação.

* **Manutenibilidade:**
    * O código-fonte deve ser organizado e seguir princípios de projeto de software, como a separação de responsabilidades.
    * O backend deve ser estruturado em uma arquitetura de camadas (Controller, Service, Repository, DTOs) para facilitar a compreensão e a evolução do sistema.
    * O frontend deve ser componentizado, com uma clara distinção entre componentes de página e componentes reutilizáveis.

---

## 2.3 - Validação das Histórias

Todas as 8 Histórias de Usuário listadas acima foram completamente implementadas, testadas manualmente e consideradas **entregues e validadas** ao final da última Sprint de implementação.
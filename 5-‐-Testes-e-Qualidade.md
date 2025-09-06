# 5 - Testes e Qualidade

## 5.1 - Descrição do Processo de Testes

Dado o foco do projeto na aplicação da metodologia SCRUM e na entrega de funcionalidades, a estratégia de testes adotada foi a de **testes manuais de ponta a ponta (end-to-end)** ao final de cada fase de implementação.

O processo de teste foi dividido em duas frentes:

1.  **Teste da API Backend:** Após a conclusão de cada endpoint (ex: `POST /transacoes`, `GET /categorias`), o mesmo era rigorosamente testado de forma isolada para garantir seu correto funcionamento. Os testes verificavam:
    * A resposta para requisições bem-sucedidas (código de status, corpo do JSON).
    * O comportamento para requisições com dados inválidos.
    * A aplicação das regras de segurança (testando rotas protegidas com e sem o token JWT).

2.  **Teste de Integração Frontend-Backend:** Após a implementação da interface no frontend, o fluxo completo era testado a partir da perspectiva do usuário. O objetivo era garantir que as ações na interface (preencher um formulário, clicar em um botão) se refletiam corretamente no backend e que os dados retornados pela API eram exibidos corretamente na tela.

---

## 5.2 - Ferramentas e Bibliotecas Utilizadas

* **Postman:** Foi a principal ferramenta utilizada para os testes da API backend. Com ele, foi possível criar, salvar e executar requisições HTTP (`GET`, `POST`, `PUT`, `DELETE`) de forma controlada, inspecionando os cabeçalhos, o corpo da requisição/resposta e os códigos de status.
* **Ferramentas de Desenvolvedor do Navegador (F12):** Essencial para a depuração e teste do frontend. As abas "Console" e "Network" foram utilizadas exaustivamente para identificar erros (como o de CORS), verificar as requisições que o React estava fazendo para a API e inspecionar a resposta. A aba "Application" foi usada para verificar o armazenamento e a remoção do token JWT no Local Storage.
* **pgAdmin:** Utilizado para a verificação final da persistência dos dados, garantindo que as operações de criação, edição e exclusão realizadas através da aplicação eram de fato refletidas no banco de dados PostgreSQL.

---

## 5.3 - Cobertura de Testes

O escopo do projeto acadêmico não previa a implementação de uma suíte de testes automatizados (testes de unidade, integração ou de UI). Ferramentas como JUnit para o backend ou Jest/React Testing Library para o frontend não foram utilizadas.

Portanto, a **cobertura de testes automatizados do código é de 0%**.

Esta foi uma decisão consciente de escopo, alinhada com o objetivo principal do trabalho, que era focar no **processo de desenvolvimento de software** utilizando SCRUM, na arquitetura da aplicação e na entrega de valor funcional, em vez de focar em práticas de Test-Driven Development (TDD) ou na automação de testes.
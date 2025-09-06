# 6 - Conclusão

## 6.1 - Lições Aprendidas

O desenvolvimento do Gestor Financeiro Pessoal foi uma jornada de aprendizado intenso que transcendeu a simples codificação, proporcionando lições valiosas em engenharia de software e gestão de projetos.

* **A Flexibilidade do SCRUM na Prática:** A decisão de pivotar a funcionalidade de "gerenciamento de categorias" para uma abordagem de "database seeding" é um exemplo prático de como o SCRUM permite adaptar o escopo para focar no que agrega mais valor, dadas as restrições de tempo. A metodologia se provou eficaz mesmo para um desenvolvedor solo.
* **A Importância Crítica da Configuração de Ambiente:** Os desafios iniciais com `npm`, o repositório Git aninhado e, principalmente, o CORS, reforçaram que um ambiente de desenvolvimento mal configurado é um dos maiores drenos de produtividade. A lição é que investir tempo na configuração correta ("setup") no início de um projeto economiza muitas horas de depuração frustrante no futuro.
* **O Poder da Depuração Sistemática:** Enfrentar erros como o `403 Forbidden` ou falhas de compilação no React exigiu uma abordagem metódica: analisar a mensagem de erro, formular hipóteses, e testá-las uma de cada vez, utilizando as ferramentas certas (Debugger, console do navegador, Postman).
* **O Valor dos DTOs e da Arquitetura em Camadas:** A decisão de refatorar a API para usar DTOs de resposta não apenas resolveu uma falha de segurança (vazamento da senha), mas também tornou a API mais limpa e desacoplada do modelo de domínio. Isso demonstrou na prática os benefícios de uma arquitetura bem definida.

---

## 6.2 - Dificuldades Encontradas

O projeto, apesar de bem-sucedido, apresentou desafios significativos que foram cruciais para o aprendizado:

* **Curva de Aprendizado do Spring Security:** A configuração inicial da autenticação com JWT foi a etapa mais complexa. Entender a interação entre o `SecurityFilterChain`, `AuthenticationManager`, `UserDetailsService` e os filtros de segurança exigiu um estudo aprofundado e um processo de depuração detalhado.
* **Comunicação Cross-Origin (CORS):** O bloqueio de requisições pelo navegador foi o impedimento técnico mais persistente. A solução inicial (via `WebMvcConfigurer`) não funcionou devido à precedência do filtro de segurança, exigindo uma solução mais robusta integrada diretamente ao `SecurityFilterChain`, o que foi um aprendizado valioso sobre o funcionamento interno do Spring.
* **Gerenciamento do Ambiente Frontend:** A cadeia de problemas com a instalação de dependências `npm`, que culminou na identificação de uma versão incorreta do `react-scripts` no `package.json`, destacou a sensibilidade do ecossistema JavaScript a pequenas falhas de configuração.

Superar essas dificuldades foi fundamental para a conclusão do projeto e para a solidificação do conhecimento nas tecnologias utilizadas.
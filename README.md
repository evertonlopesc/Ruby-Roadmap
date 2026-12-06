# Roadmap Ruby e Ruby on Rails

Uma trilha prática, em português, para aprender Ruby e construir aplicações web com Rails — dos primeiros programas à publicação de um projeto com testes.

Este guia é voltado a quem está começando em programação e a quem já desenvolve em outra linguagem. Não há prazo obrigatório: avance conforme conseguir aplicar e explicar o que aprendeu.

## Como usar este roadmap

- **Comece pelo seu nível.** Se já domina uma etapa, faça a entrega proposta e siga adiante.
- **Escolha um recurso principal por etapa.** Use os demais para consultar dúvidas; não é necessário terminar todos os cursos.
- **Pratique desde o início.** Digite, modifique, investigue erros e construa algo além do exemplo do tutorial.
- **Versione seus projetos.** Registre pequenas mudanças com mensagens de commit claras.
- **Estude inglês em paralelo.** Comece lendo mensagens de erro e trechos de documentação; fluência não é pré-requisito para iniciar.
- **Use IA com senso crítico.** Peça explicações, revise o código e confirme o comportamento com documentação e testes. Consiga explicar o que entrou no projeto.

Os critérios de cada etapa são pontos de verificação, não provas de memorização. Consultar documentação faz parte do trabalho.

## Visão geral

| Etapa | Foco | Entrega prática |
| --- | --- | --- |
| 1 | Ambiente, terminal e Git | Primeiro programa versionado |
| 2 | Fundamentos de Ruby | Aplicação de terminal |
| 3 | Organização de código e testes | Aplicação Ruby testada |
| 4 | Fundamentos da web | Página acessível e exploração de HTTP |
| 5 | SQL e modelagem de dados | Banco relacional com consultas |
| 6 | Rails e MVC | Aplicação web com regras de negócio |
| 7 | Autenticação e segurança | Acesso protegido por usuário |
| 8 | Testes web e integração contínua | Fluxos principais verificados automaticamente |
| 9 | Publicação e operação | Aplicação publicada e documentada |
| 10 | Evolução | Uma melhoria guiada por uma necessidade real |

**Caminho sugerido:** ambiente → Ruby → testes → web e SQL → Rails → segurança → publicação. Testes, Git e documentação acompanham todo o percurso.

## 1. Prepare o ambiente e aprenda Git

### Aprenda

- Navegar no terminal, criar e mover arquivos, executar programas e usar variáveis de ambiente.
- Instalar Ruby e conferir a versão com `ruby -v`.
- Usar `irb` para experimentar a linguagem e executar arquivos com `ruby arquivo.rb`.
- Entender o papel de RubyGems, Bundler, `Gemfile` e `Gemfile.lock`.
- Usar `git init`, `status`, `diff`, `add`, `commit`, `log`, branches e repositórios remotos.
- Criar um `.gitignore` e manter senhas e credenciais fora do repositório.

Escolha **um** gerenciador de versões adequado ao seu sistema, como rbenv, mise ou asdf. No Windows, consulte também RubyInstaller e WSL. Não é necessário trocar de sistema operacional para começar.

Use versões estáveis e mantidas de Ruby e Rails, verificando a compatibilidade na documentação. Em um projeto existente, siga as versões definidas pelo projeto. Consulte a documentação correspondente à versão instalada; tutoriais antigos podem usar comandos e ferramentas diferentes.

### Recursos

- [Instalação de Ruby — documentação oficial](https://www.ruby-lang.org/en/documentation/installation/)
- [Bundler — documentação oficial](https://bundler.io/)
- [Pro Git — livro gratuito em português](https://git-scm.com/book/pt-br/v2)

**Entrega:** publique um repositório com um programa Ruby simples e um README explicando como executá-lo.

**Pode avançar quando:** conseguir executar o programa, inspecionar uma alteração com `git diff` e registrar um commit sem enviar segredos ao repositório.

## 2. Aprenda os fundamentos de Ruby

### Aprenda

- Valores, variáveis, strings, símbolos, números, booleanos e `nil`.
- Condicionais, repetição, métodos, argumentos e valores de retorno.
- Arrays, hashes e operações com coleções.
- Blocos e métodos de `Enumerable`, como `each`, `map`, `select` e `reduce`.
- Entrada e saída, leitura de arquivos e serialização em JSON.
- Tratamento de exceções e interpretação de mensagens de erro.
- Decomposição de problemas em passos menores, algoritmos e estruturas de dados básicas.

### Recursos

- [Ruby em vinte minutos — tutorial oficial em português](https://www.ruby-lang.org/pt/documentation/quickstart/)
- [Documentação de Ruby por versão](https://docs.ruby-lang.org/en/)
- [Exercism — trilha de Ruby](https://exercism.org/tracks/ruby)
- [Curso Ruby Puro — OneBitCode, em português](https://www.youtube.com/playlist?list=PLdDT8if5attEOcQGPHLNIfnSFiJHhGDOZ)

**Entrega:** construa um gerenciador de despesas no terminal, com cadastro, listagem, filtro por categoria e totalização. Salve os dados em arquivo para recuperá-los ao abrir o programa novamente.

**Pode avançar quando:** conseguir resolver uma nova funcionalidade usando métodos e coleções, tratar entradas inválidas e explicar o código sem depender do tutorial.

## 3. Organize o código e comece a testar

### Aprenda

- Objetos, classes, estado, encapsulamento e responsabilidades.
- Módulos, composição e herança: entenda as diferenças antes de escolher uma abordagem.
- Separar regras de negócio de entrada e saída.
- Usar dependências com Bundler e organizar arquivos com `require` e `require_relative`.
- Escrever testes com preparação, execução e verificação do resultado.
- Cobrir casos comuns, limites e erros; refatorar mantendo o comportamento.
- Depurar com mensagens de erro, backtraces e o debugger.

Comece com **Minitest ou RSpec**. Aprenda uma ferramenta e escreva testes úteis antes de comparar estilos. TDD é uma prática que você pode experimentar depois de entender o ciclo de testes e refatoração.

### Recursos

- [Minitest](https://github.com/minitest/minitest)
- [RSpec](https://rspec.info/)
- [Debugger de Ruby](https://github.com/ruby/debug)
- [Introdução a testes automatizados com Ruby — Rodrigo Serradura, em português](https://serradura.github.io/pt-BR/blog/introducao-a-testes-automatizados-com-ruby/)

**Entrega:** reorganize o gerenciador de despesas e adicione testes para cálculos, filtros e entradas inválidas.

**Pode avançar quando:** conseguir executar a suíte, observar um teste falhar por uma mudança de comportamento e corrigir a causa. Os testes devem verificar resultados, sem depender desnecessariamente da organização interna do código.

## 4. Entenda os fundamentos da web

### Aprenda

- Relação entre navegador, servidor, DNS e uma URL.
- HTTP: requisições, respostas, métodos, códigos de status e cabeçalhos.
- HTTPS, cookies, sessões e diferenças entre autenticação e autorização.
- HTML semântico, formulários, CSS básico e acessibilidade.
- JavaScript básico: eventos, DOM e requisições com `fetch`.
- Ferramentas de desenvolvedor do navegador, especialmente as abas Network e Console.

Você não precisa dominar um framework JavaScript para começar com Rails.

### Recursos

- [MDN — Aprendendo desenvolvimento web](https://developer.mozilla.org/pt-BR/docs/Learn_web_development)
- [MDN — HTTP](https://developer.mozilla.org/pt-BR/docs/Web/HTTP)
- [MDN — Acessibilidade](https://developer.mozilla.org/pt-BR/docs/Web/Accessibility)

**Entrega:** crie uma página de despesas com formulário, tabela e estilos básicos. Inspecione uma requisição no navegador e identifique método, status e conteúdo da resposta.

**Pode avançar quando:** conseguir explicar o percurso de um formulário até o servidor e usar a página com teclado, campos rotulados e estrutura de títulos coerente.

## 5. Aprenda SQL e modelagem relacional

### Aprenda

- Tabelas, tipos, chaves primárias e estrangeiras.
- Relacionamentos um para muitos e muitos para muitos.
- `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `JOIN`, agregações e agrupamentos.
- Restrições de integridade, valores nulos, unicidade e transações.
- Índices, seus custos e noções de análise de consultas.

Escolha um banco para praticar. SQLite permite começar com pouca configuração; PostgreSQL é uma opção para aprofundar conhecimentos. Aprenda SQL também fora do ORM.

### Recursos

- [SQLite — documentação](https://www.sqlite.org/docs.html)
- [PostgreSQL — tutorial oficial](https://www.postgresql.org/docs/current/tutorial.html)

**Entrega:** modele usuários, despesas e categorias. Escreva consultas para calcular despesas por usuário, categoria e período.

**Pode avançar quando:** conseguir explicar os relacionamentos, usar um `JOIN` e demonstrar como uma restrição no banco impede um dado inválido.

## 6. Construa sua primeira aplicação Rails

### Aprenda

- Convenções do Rails e ciclo de uma requisição no padrão MVC.
- Rotas REST, controllers, parâmetros, views, layouts e formulários.
- Active Record: migrations, associações, validações e consultas.
- Diferença entre validações na aplicação e restrições no banco.
- Tratamento de erros, mensagens de feedback e paginação de listagens.
- Turbo e Stimulus para interatividade, conforme a necessidade.
- Organização de CSS e JavaScript na versão utilizada pelo projeto.

Siga primeiro o tutorial oficial. Ele apresenta ferramentas como Propshaft, import maps e o gerador de autenticação no contexto de uma aplicação. Webpacker pode aparecer em projetos antigos; estude-o quando precisar manter um deles.

### Recursos

- [Getting Started with Rails](https://guides.rubyonrails.org/getting_started.html)
- [Active Record Basics](https://guides.rubyonrails.org/active_record_basics.html)
- [Active Record Query Interface](https://guides.rubyonrails.org/active_record_querying.html)
- [Rails Routing](https://guides.rubyonrails.org/routing.html)
- [Hotwire — Turbo e Stimulus](https://hotwired.dev/)

**Entrega:** transforme o gerenciador de despesas em uma aplicação web, com categorias, filtros e resumo mensal. Adicione testes das regras de negócio desde essa etapa.

**Pode avançar quando:** conseguir acompanhar uma requisição da rota ao banco e à resposta, implementar uma funcionalidade além do scaffold e tratar formulários inválidos.

## 7. Implemente autenticação, autorização e segurança

### Aprenda

- Login, logout, sessões e armazenamento seguro de senhas.
- Recuperação de acesso e cuidados com dados pessoais.
- Autorização por recurso: quem pode visualizar, alterar ou excluir cada registro.
- CSRF, XSS, SQL injection e uso seguro dos recursos do framework.
- Filtragem de parâmetros, proteção de credenciais e remoção de dados sensíveis dos logs.
- Atualizações de dependências e limites para operações que possam sofrer abuso.

Use recursos e bibliotecas mantidos. O gerador de autenticação do Rails pode ser um ponto de partida; as regras de autorização continuam sendo responsabilidade da aplicação.

### Recursos

- [Securing Rails Applications](https://guides.rubyonrails.org/security.html)
- [OWASP Top 10 — riscos de segurança em aplicações web](https://owasp.org/www-project-top-ten/)

**Entrega:** adicione usuários à aplicação. Cada pessoa deve acessar somente suas próprias despesas, inclusive quando tentar alterar o identificador na URL ou enviar uma requisição diretamente.

**Pode avançar quando:** os testes verificarem acesso permitido e negado, e você conseguir explicar por que esconder um botão na interface não protege uma operação no servidor.

## 8. Teste os fluxos e automatize as verificações

### Aprenda

- Testes de modelos e regras de negócio.
- Testes de requisições ou integração para rotas, respostas e permissões.
- Testes de sistema para jornadas importantes no navegador.
- Dados de teste, isolamento e uso criterioso de mocks.
- Integração contínua (CI) para executar testes a cada mudança.
- Análise estática e verificações de segurança com ferramentas como RuboCop, Brakeman e bundler-audit.

Escolha testes pelo risco e pelo comportamento que precisam proteger. Cobertura de código é uma informação auxiliar; um percentual isolado não demonstra a qualidade da suíte.

### Recursos

- [Testing Rails Applications](https://guides.rubyonrails.org/testing.html)
- [RSpec Rails — alternativa para projetos que usam RSpec](https://github.com/rspec/rspec-rails)
- [RuboCop](https://docs.rubocop.org/rubocop/)
- [Brakeman](https://brakemanscanner.org/)
- [bundler-audit](https://github.com/rubysec/bundler-audit)

**Entrega:** automatize os testes no serviço de CI do repositório. Cubra cadastro de despesa, cálculo do resumo e tentativa de acesso a dados de outro usuário.

**Pode avançar quando:** uma alteração que quebra um fluxo importante for detectada pela CI e você conseguir investigar a falha.

## 9. Publique e aprenda a operar a aplicação

### Aprenda

- Diferenças entre desenvolvimento, teste e produção.
- Configuração por ambiente, credenciais e processo de build.
- Servidor de aplicação, como Puma, e papel de um proxy reverso.
- Banco de produção, migrations, HTTPS e persistência de arquivos.
- Logs, acompanhamento de erros e verificações de saúde.
- Backup e restauração de dados; recuperação após uma publicação com problema.
- Docker: imagem, container, volume e rede, quando fizer parte da implantação escolhida.

Escolha uma forma de publicação compatível com seu orçamento e experiência. Uma plataforma gerenciada ou um servidor com Kamal são caminhos possíveis. Entenda onde ficam os dados e como recuperá-los.

### Recursos

- [Configuring Rails Applications](https://guides.rubyonrails.org/configuring.html)
- [Puma](https://puma.io/)
- [Docker — introdução](https://docs.docker.com/get-started/)
- [Kamal — documentação](https://kamal-deploy.org/)

**Entrega:** publique a aplicação e escreva instruções de instalação, execução dos testes e implantação. Inclua capturas de tela e dados de demonstração sem informações pessoais reais.

**Pode avançar quando:** outra pessoa conseguir executar o projeto pelo README e você conseguir localizar um erro nos logs, realizar um backup e testar a restauração.

## 10. Evolua conforme os problemas aparecerem

Estes assuntos são aprofundamentos. Escolha um problema concreto, meça o comportamento e só então avalie uma ferramenta.

| Necessidade | O que estudar | Referência inicial |
| --- | --- | --- |
| Enviar e-mails ou executar trabalho fora da requisição | Active Job, filas, retries e idempotência; Active Mailer | [Active Job](https://guides.rubyonrails.org/active_job_basics.html) e [Action Mailer](https://guides.rubyonrails.org/action_mailer_basics.html) |
| Reduzir trabalho repetido | Cache, expiração e invalidação | [Caching with Rails](https://guides.rubyonrails.org/caching_with_rails.html) |
| Investigar lentidão no banco | Consultas N+1, eager loading, índices e planos de execução | [Active Record Query Interface](https://guides.rubyonrails.org/active_record_querying.html) |
| Integrar outro cliente ou sistema | APIs HTTP, JSON, contratos, autenticação, paginação e tratamento de erros | [Rails API-only Applications](https://guides.rubyonrails.org/api_app.html) |
| Atualizar a interface em tempo real | Turbo Streams, WebSockets e Action Cable | [Action Cable](https://guides.rubyonrails.org/action_cable_overview.html) |
| Receber arquivos | Active Storage, limites e permissões de acesso | [Active Storage](https://guides.rubyonrails.org/active_storage_overview.html) |
| Oferecer outros idiomas | Internacionalização, datas, moedas e fusos horários | [Rails Internationalization](https://guides.rubyonrails.org/i18n.html) |
| Melhorar busca textual | Recursos do banco; depois, avaliar um mecanismo dedicado | [Busca textual no PostgreSQL](https://www.postgresql.org/docs/current/textsearch.html) |
| Integrar serviços por mensagens | Entrega, duplicação, ordenação e consumidores; avaliar RabbitMQ ou Kafka | [RabbitMQ](https://www.rabbitmq.com/docs) e [Kafka](https://kafka.apache.org/documentation/) |
| Atender consultas específicas de clientes | Avaliar contratos REST e GraphQL segundo os requisitos | [GraphQL Ruby](https://graphql-ruby.org/) |

Para jobs, comece entendendo Active Job e o backend usado pelo projeto. Solid Queue é o backend padrão a partir do Rails 8; outras soluções podem ser adequadas a outros contextos.

**Entrega:** escolha uma melhoria e documente o problema, a solução, as alternativas consideradas e como verificou o resultado.

## Projeto de portfólio: gerenciador de despesas

Você pode evoluir o mesmo projeto durante a trilha ou escolher outro domínio, como biblioteca, agenda ou gestão de tarefas. O importante é praticar regras de negócio e decisões próprias.

Checklist de conclusão:

- [ ] Instalação e execução documentadas, com versões e pré-requisitos.
- [ ] Cadastro, edição, listagem e exclusão com validações e feedback.
- [ ] Relacionamentos e restrições coerentes no banco.
- [ ] Autenticação e autorização verificadas por testes.
- [ ] Filtros e um relatório ou resumo útil.
- [ ] Interface utilizável com teclado e em telas pequenas.
- [ ] Testes dos comportamentos importantes executados pela CI.
- [ ] Aplicação publicada, com logs e procedimento de backup e restauração.
- [ ] Histórico de commits compreensível e nenhuma credencial versionada.
- [ ] README com demonstração, decisões técnicas e limitações conhecidas.

## Recursos complementares e comunidade

### Trilhas e prática

- [The Odin Project — Full Stack Ruby on Rails, em inglês](https://www.theodinproject.com/paths/full-stack-ruby-on-rails)
- [Exercism — exercícios de Ruby](https://exercism.org/tracks/ruby)
- [roadmap.sh — referência complementar](https://roadmap.sh/)

### Conteúdo em português

- [Fábio Akita — aprender a aprender](https://youtu.be/oUPaJxk6TZ0)
- [Fábio Akita — história de Ruby on Rails](https://youtu.be/oEorhw5r2Do)
- [Rodrigo Serradura — artigos sobre Ruby e testes](https://serradura.github.io/pt-BR/)
- [Eustáquio Rangel — livros](https://eustaquiorangel.com/livros)
- [Ruby Brasil — comunidade no Telegram](https://t.me/rubybrasil)

Conteúdos antigos podem continuar úteis para fundamentos. Antes de seguir instruções de instalação ou copiar configurações, confira a versão utilizada e compare com a documentação do seu projeto.

Ao pedir ajuda, compartilhe o objetivo, o erro completo, as versões utilizadas e um exemplo mínimo que reproduza o problema. Remova senhas, tokens e dados pessoais.

## Como contribuir

Sugestões de correção, acessibilidade e recursos gratuitos em português são bem-vindas por issue ou pull request.

Ao sugerir um recurso, informe:

- Qual etapa ele ajuda a aprender e por quê.
- Idioma, pré-requisitos e se há conteúdo pago.
- Versão de Ruby ou Rails utilizada, quando aplicável.
- Qual recurso ele complementa ou substitui, evitando listas repetitivas.

Priorize documentação oficial, exemplos reproduzíveis e materiais com objetivos claros. Para relatar um link quebrado, inclua o endereço e, se possível, uma alternativa.

---

Este roadmap reúne uma trilha sugerida, não uma lista de exigências para conseguir uma vaga. Aprender, construir, revisar e compartilhar fazem parte do mesmo processo.

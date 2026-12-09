# Referência de Estilos Arquiteturais e Distorções em Legado

Use este guia na **Fase 2** para classificar a arquitetura observada no código com base em evidências concretas. Evite rotular uma base com um único padrão se houver mistura de estilos ou divergência entre a organização de pastas e o fluxo real de execução.

---

## 1. Estilos Arquiteturais Comuns

### MVC (Model–View–Controller) e Derivados (MVVM, MVP, Action-Domain-Responder)
- **Sinais estruturais:** Pastas `models/`, `views/`, `controllers/` (ou `requests/`, `resources/`, `components/`).
- **Fluxo esperado:** Entrada (rota/controller) valida e delega → Model/Service manipula dados e regras → View/Response renderiza ou serializa.
- **Distorções em legado:**
  - *Fat Controllers:* controllers com validação, consulta complexa, regra de negócio e formatação misturadas.
  - *Fat Models / Active Record inchado:* modelos concentrando validações, webhooks, e-mails e regras transversais.
  - *Vazamento de view/DTO:* entidades de persistência retornadas diretamente na resposta HTTP/API.

### Layered / N-Tier (Em Camadas / Service-Driven)
- **Sinais estruturais:** Camadas horizontais como `controllers`/`api`, `services`, `repositories`, `models`/`entities`, `dtos`.
- **Fluxo esperado:** Dependência unidirecional de cima para baixo (ex.: Interface/Controller → Service → Repository → Banco).
- **Distorções em legado:**
  - *Pass-through layers:* services ou repositories que apenas repassam chamadas sem agregar valor, ou que são pulados diretamente pelo controller.
  - *Dependência circular ou invertida:* repositories chamando services ou regras de negócio espalhadas em queries/triggers do banco.

### Clean Architecture / Onion Architecture
- **Sinais estruturais:** Separação por círculos/camadas de dependência (`Domain`/`Entities`, `Application`/`UseCases`, `Infrastructure`/`Persistence`/`External`, `Presentation`/`API`), com interfaces de porta definidas nas camadas internas.
- **Fluxo esperado:** Dependências apontam **sempre para dentro** (camadas externas dependem de abstrações/casos de uso internos; domínio não depende de framework nem de banco).
- **Distorções em legado:**
  - *Clean só no nome:* pastas `Domain` ou `UseCases` existem, mas entidades têm anotações de ORM/HTTP/serialização ou `UseCase` instancia cliente HTTP/SQL diretamente.
  - *Excesso de mapeamento vazio:* dezenas de DTOs/Mappers idênticos para entidades triviais sem ganho de isolamento.

### Hexagonal (Ports & Adapters)
- **Sinais estruturais:** Núcleo de aplicação/domínio com *Ports* (interfaces de entrada/saída) e *Adapters* (HTTP/REST, mensageria, banco, filas, arquivos).
- **Fluxo esperado:** Adaptadores externos traduzem protocolos e chamam portas/casos de uso do núcleo; adaptadores de saída implementam portas usadas pelo núcleo.
- **Distorções em legado:**
  - *Acoplamento disfarçado:* adaptadores chamam uns aos outros ou o domínio importa pacotes de infraestrutura diretamente.
  - *Ports artificiais:* interfaces com uma única implementação usadas apenas como boilerplate.

### CQRS (Command Query Responsibility Segregation)
- **Sinais estruturais:** Separação explícita entre operações de escrita (`Commands` / `CommandHandlers`) e leitura (`Queries` / `QueryHandlers`), frequentemente com mediators, projections ou modelos de leitura distintos.
- **Fluxo esperado:** Comandos alteram estado e aplicam regras/eventos; queries lêem dados otimizados sem mutar estado de negócio.
- **Distorções em legado:**
  - *CQRS sem separação real:* `Command` e `Query` apontam para o mesmo serviço/repositório genérico e só mudam o sufixo da classe.
  - *Queries com efeito colateral:* handlers de leitura executando escritas, caches impuros ou regras de negócio pesadas.

### Modular Monolith (Monólito Modular)
- **Sinais estruturais:** Aplicação única implantável dividida em módulos de domínio/negócio bem delimitados (ex.: `billing`, `inventory`, `auth`, `users`), com fronteiras internas de pacote/namespace/API interna.
- **Fluxo esperado:** Cada módulo encapsula seu próprio ciclo/dados e comunica-se com outros módulos por interfaces/eventos/contratos explícitos, evitando acesso irrestrito às tabelas internas alheias.
- **Distorções em legado:**
  - *Big Ball of Mud disfarçado de módulos:* pastas por domínio existem, mas todos os módulos importam classes internas uns dos outros e compartilham tabelas sem fronteira.

### Microserviços / Serviços Distribuídos / Event-Driven
- **Sinais estruturais:** Múltiplos serviços independentes ou workers/consumers assíncronos (HTTP/gRPC interno, filas, brokers como RabbitMQ/Kafka/SQS, eventos de domínio, outbox/inbox).
- **Fluxo esperado:** Serviços com ciclo de deploy próprio ou fluxos assíncronos desacoplados por eventos/mensagens e contratos claros.
- **Distorções em legado:**
  - *Monólito distribuído:* vários serviços acoplados via chamadas síncronas encadeadas e banco compartilhado, exigindo deploy coordenado.
  - *Eventos órfãos:* publicação/consumo de eventos sem rastreabilidade de schema, idempotência ou tratamento de falha.

---

## 2. Como Classificar na Fase 2

1. **Arquitetura Declarada vs. Real:** Compare o que a estrutura de pastas/documentação sugere com o que os arquivos de fluxo (rotas, controllers, services, use cases, models, queries) realmente fazem.
2. **Identifique Hibridismo:** É comum combinar estilos por contexto (ex.: **Monólito Modular** com **MVC/Layered** nos módulos padrão, **CQRS** em fluxos críticos e **workers** assíncronos). Registre o padrão **predominante** e os **secundários**.
3. **Registre Distorções com Evidência:** Aponte onde a implementação foge do padrão (ex.: regra em controller, acoplamento direto ao ORM, cruzamento livre entre módulos) citando os caminhos observados.
4. **Marque Incertezas (`⚠️ Incerto`):** Quando a organização ainda for ambígua antes de inspecionar entidades e regras a fundo, deixe explícito o que será validado na **Fase 3**.

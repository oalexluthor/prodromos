# Fase 2 — Arquitetura & Módulos

## Objetivo
Identificar a topologia arquitetural real da aplicação (estilo predominante, padrões híbridos e distorções em relação ao desenho declarado), delimitar os módulos principais do sistema, mapear a superfície de entrada/dados/testes e gerar o entregável `.code-map/deliverables/02-arquitetura-e-modulos.md`.

## Insumos Obrigatórios Antes de Iniciar
- Leia `.code-map/deliverables/01-stack-e-estrutura.md` (entregável da Fase 1).
- Consulte `references/arquiteturas-resumo.md` para padronizar a classificação de estilos e distorções.

## Regras Específicas da Fase 2
- **Não** mapear em detalhe cada coluna de tabela, entidade de domínio ou regra de negócio linha a linha nesta fase — isso pertence à **Fase 3**. Aqui o foco é **estrutura, fronteiras de módulos, camadas e fluxos macro**.
- **Separe** arquitetura declarada/estrutural (ex.: pastas e convenções) da arquitetura real observada nos fluxos de código, registrando hibridismo e distorções.
- **Sempre** cite caminhos de arquivos, diretórios, rotas/controllers, models/migrations ou testes como evidência. Marque como `⚠️ Incerto` o que ainda exigir leitura mais profunda nas Fases 3 ou 4.

---

## Instruções por Item do Sub-tracker

### Item 2.1 — Topologia macro, camadas e estilo arquitetural
1. Com base em `01-stack-e-estrutura.md` e em `references/arquiteturas-resumo.md`, inspecione a organização de camadas/pastas (ex.: controllers/routes, services/use cases, repositories/models/entities, DTOs/requests/responses, workers/jobs/eventos).
2. Classifique o estilo arquitetural **predominante** e eventuais **padrões híbridos/secundários** (ex.: Monólito Modular + Layered/MVC + CQRS parcial + filas).
3. Registre **distorções observadas** (ex.: *Fat Controllers*, *pass-through services*, acoplamento direto a ORM/HTTP, divergência entre nome de pasta e responsabilidade real) e o **fluxo macro de requisição/execução**.
4. Atualize a seção **1. Topologia e Estilo Arquitetural** de `.code-map/deliverables/02-arquitetura-e-modulos.md`.

### Item 2.2 — Delimitação dos módulos principais e fronteiras
1. Identifique os **módulos principais** da aplicação observando:
   - Pastas de domínio/feature (`src/<dominio>/`, `app/<dominio>/`, `internal/<dominio>/`, namespaces/pacotes);
   - Agrupamentos de rotas, controllers, handlers, comandos, eventos ou menus/telas;
   - Acoplamento e fronteiras entre módulos (dependências diretas, eventos/mensageria, utilitários compartilhados).
2. Para cada módulo identificado, registre: nome, pasta(s)/caminho(s), responsabilidade macro aparente, dependências principais e nível de clareza/isolamento (`⚠️ Incerto` se as fronteiras estiverem difusas).
3. Atualize a seção **2. Módulos Principais e Fronteiras** de `.code-map/deliverables/02-arquitetura-e-modulos.md`.

### Item 2.3 — Superfície de dados, integrações externas e testes
1. Faça o levantamento **superficial** da camada de dados: liste diretórios/arquivos de migrations, DDL/schemas, ORM models/entities, stored procedures/views/triggers (se visíveis) e como os módulos acessam ou compartilham o banco.
2. Identifique integrações externas, filas/brokers, jobs agendados, APIs terceiras ou webhooks referenciados na estrutura/configuração/camada de infraestrutura.
3. Levante a superfície de testes: frameworks de teste identificados e contagem/localização aproximada de arquivos de teste (ex.: `*.test.*`, `*.spec.*`, `*Test.java`, `*Tests.cs`, `test_*.py`), indicando o que já é possível inferir sobre a cobertura estrutural.
4. Atualize a seção **3. Dados, Integrações e Superfície de Testes** de `.code-map/deliverables/02-arquitetura-e-modulos.md`.

### Item 2.4 — Consolidar entregável `02-arquitetura-e-modulos.md` e preparar Fase 3
1. Revise `.code-map/deliverables/02-arquitetura-e-modulos.md` para verificar coerência com a Fase 1, ausência de placeholders vazios e evidências em todas as seções.
2. Preencha a seção **4. Lacunas e Guia para a Fase 3** listando os módulos/áreas que devem guiar a decomposição de entidades e regras de negócio na Fase 3.
3. Confirme que o arquivo está salvo e pronto para o fechamento da Fase 2.

---

## Template do Entregável: `.code-map/deliverables/02-arquitetura-e-modulos.md`

```markdown
# Fase 2 — Arquitetura & Módulos: [Nome do Projeto]

## 1. Topologia e Estilo Arquitetural
- **Estilo predominante:** [Ex.: Monólito Modular / Layered / MVC / Clean / Hexagonal / CQRS / ⚠️ Incerto]
- **Padrões secundários / Hibridismo:** [Listar combinações observadas ou `Nenhum evidente`]
- **Arquitetura declarada vs. real:** [Resumo comparativo entre estrutura/nomes e comportamento observado]
- **Distorções e antipadrões arquiteturais observados:**
  - `[Distorção]` — [Onde ocorre e evidência]
- **Fluxo macro de execução / requisição:**
```text
[Camada/Componente A] -> [Camada/Componente B] -> [Camada/Componente C]

```

* **Evidências:** [Caminhos verificados]

## 2. Módulos Principais e Fronteiras

| Módulo | Caminho(s) / Escopo | Responsabilidade Macro | Acoplamento / Fronteira | Status |
| --- | --- | --- | --- | --- |
|  |  |  |  | `Claro` / `Híbrido` / `⚠️ Incerto` |

* **Observações sobre fronteiras e dependências entre módulos:** [Preencher]

## 3. Dados, Integrações e Superfície de Testes

* **Camada de dados (levantamento superficial):**
* *Migrations / DDL / Schema:* `[caminhos]`
* *ORM / Models / Entities (visão geral):* `[caminhos]`
* *Compartilhamento de dados / Banco:* [Banco único, múltiplos bancos, schemas, risco de acoplamento]


* **Integrações externas, filas e jobs:**
* `[Integração / Fila / Job]` — [Finalidade e evidência]


* **Superfície de testes:**
* *Frameworks:* [Listar]
* *Arquivos de teste encontrados:* [Contagem aproximada e pastas/padrões]
* *Observação:* [Limitações da contagem e pontos críticos sem teste evidente]



## 4. Lacunas e Guia para a Fase 3

* **Módulos prioritários para análise de domínio e regras:** [Listar na ordem sugerida]
* **Pontos em aberto (`⚠️ Incerto`) para investigar na Fase 3:** [Listar]

```

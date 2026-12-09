# Fase 3 — Domínio, Entidades & Regras de Negócio

## Objetivo
Mapear as convenções globais de dados, identificar as entidades/tabelas, enums, relacionamentos e localizar onde residem (e o que fazem) as regras de negócio de cada módulo principal, gerando o entregável `.code-map/deliverables/03-dominio-e-regras.md`.

## Insumos Obrigatórios Antes de Iniciar
- Leia `.code-map/deliverables/02-arquitetura-e-modulos.md` (entregável da Fase 2), especialmente os módulos principais e o guia/lacunas da Fase 3.
- Consulte `.code-map/deliverables/01-stack-e-estrutura.md` apenas quando precisar confirmar detalhes de stack, ORM ou caminhos de persistência.

## Regras Específicas da Fase 3
- **Não** faça leitura cega de toda e qualquer classe do projeto nem gere "diário linha a linha" de DTOs triviais, getters/setters ou *wrappers* vazios. Faça **triagem por papel** dentro do módulo e leia a fundo o que define **entidades/estrutura de dados** e **regras de negócio**.
- **Não** descreva fluxos completos de tela ou endpoint ponta a ponta nesta fase — isso pertence à **Fase 4** (*Features & Fluxos Funcionais*). Aqui o foco é **entidades, relações, estados/enums e localização/conteúdo das regras de negócio**.
- **Sempre** cite caminhos de arquivos, classes, funções, queries/migrations ou tabelas como evidência. Se houver ambiguidade ou ausência de clareza, marque como `⚠️ Incerto`.

---

## Como o Sub-tracker da Fase 3 é Montado
- O template `.code-map/trackers/03-dominio-e-regras.md` contém:
  1. Um item inicial (**3.1**) para **convenções globais de dados e persistência**;
  2. Uma seção dinâmica com **1 item por módulo principal** identificado na Fase 2 (ex.: `3.2 — Módulo: [Nome do Módulo]`);
  3. Um item final para **consolidar e revisar** `.code-map/deliverables/03-dominio-e-regras.md`.
- Se o sub-tracker copiado ainda tiver marcadores de módulo pendentes de preenchimento a partir da Fase 2, substitua-os pelos módulos reais listados em `02-arquitetura-e-modulos.md` antes de avançar.

---

## Instruções por Tipo de Item do Sub-tracker

### Item 3.1 — Convenções globais de dados e persistência
1. Inspecione migrations, DDL/schemas, configurações de ORM ou padrões de *models*/entidades para identificar convenções recorrentes no banco/persistência:
   - Padrão de chaves primárias (UUID, BigInt/serial, chaves compostas, etc.) e chaves estrangeiras;
   - Padrão de timestamps (`created_at`, `updated_at`, *soft delete* / exclusão lógica, auditoria);
   - Representação de valores monetários (inteiro em centavos, decimal/numeric, float, etc.);
   - Padrões de *enums*, status ou *check constraints* e onde residem objetos de banco relevantes (views, stored procedures, triggers, functions).
2. Atualize a seção **1. Convenções Globais de Dados** de `.code-map/deliverables/03-dominio-e-regras.md`.

### Itens de Módulo (ex.: 3.2, 3.3, ...) — Análise de Entidades e Regras por Módulo
Para **apenas 1 módulo por passo**:
1. **Triagem leve de arquivos:** Liste os arquivos relevantes do módulo agrupados por papel:
   - *Dados / Persistência:* entities, models, schemas, migrations, repositories/queries.
   - *Regras / Lógica:* services, use cases, domain services, handlers, validators, policies, state machines/enums.
   - *Baixa prioridade / Ruído:* DTOs simples, mappers diretos ou arquivos sem lógica de domínio (registre apenas o que for relevante).
2. **Entidades, enums e relacionamentos:** Identifique as entidades/models/tabelas do módulo, o que cada uma representa no domínio, campos/enums críticos e relacionamentos (1:1, 1:N, N:N, inclusive com entidades de outros módulos).
3. **Onde estão e o que fazem as regras de negócio:** Leia os arquivos de lógica, validações, estados e consultas críticas do módulo para mapear:
   - *Onde* cada regra reside (classe/arquivo/função/query/trigger);
   - *O que* a regra faz (validações, cálculos, transições de estado, permissões de domínio, efeitos colaterais);
   - *Onde* a regra aparece fora do lugar esperado (ex.: regra em controller, query bruta ou banco), marcando `⚠️ Incerto` quando a intenção não ficar clara.
4. **Atualize o bloco do módulo** na seção **2. Entidades e Regras de Negócio por Módulo** e acrescente os relacionamentos/pontos transversais relevantes na seção **3. Relacionamentos e Localização de Regras**.

### Item Final da Fase — Consolidar `03-dominio-e-regras.md`
1. Revise todas as seções de `.code-map/deliverables/03-dominio-e-regras.md` para conferir consistência entre os módulos, ausência de placeholders não preenchidos e evidências em todas as afirmações.
2. Consolide em **3. Relacionamentos e Localização de Regras** o panorama de onde as regras de negócio costumam morar no sistema e os desvios recorrentes.
3. Preencha **4. Lacunas e Guia para a Fase 4** indicando entidades/regras críticas e pontos incertos (`⚠️ Incerto`) a observar durante o mapeamento das features e fluxos.

---

## Template do Entregável: `.code-map/deliverables/03-dominio-e-regras.md`

```markdown
# Fase 3 — Domínio, Entidades & Regras de Negócio: [Nome do Projeto]

## 1. Convenções Globais de Dados
- **Chaves Primárias (PK) e Estrangeiras (FK):** [Padrão observado e evidências]
- **Timestamps, Auditoria e Exclusão Lógica:** [Padrão observado e evidências]
- **Valores Monetários:** [Padrão observado e evidências, ex.: centavos, decimal, ou `⚠️ Incerto`]
- **Enums, Estados e Objetos de Banco (Views/SPs/Triggers):** [Padrão observado e evidências]

## 2. Entidades e Regras de Negócio por Módulo

### Módulo: `[Nome do Módulo]`
- **Arquivos inspecionados (por papel):**
  - *Dados/Persistência:* `[caminhos]`
  - *Regras/Lógica:* `[caminhos]`
  - *Ignorados / Baixa prioridade:* `[resumo ou caminhos]`
- **Entidades e Enums:**
  - `[Entidade / Tabela]` (`[arquivo/origem]`): [Papel no domínio, campos/enums chave e relações principais]
- **Regras de Negócio (Onde Estão e O Que Fazem):**
  - `[Regra / Invariante / Cálculo / Transição]` — *Local:* `[arquivo/classe/método/query]` — *Comportamento:* [Descrição objetiva] — *Status:* `Confirmado` / `⚠️ Incerto`
- **Desvios e Observações do Módulo:** [Regras fora da camada esperada, acoplamentos ou pontos incertos]

## 3. Relacionamentos e Localização de Regras
- **Relacionamentos relevantes entre entidades/módulos:**
  - `[Entidade A]` -> `[Entidade B]` ([1:1 / 1:N / N:N / ⚠️ Incerto]): [Contexto e evidência]
- **Onde residem as regras de negócio no sistema:** [Resumo da distribuição por camada/arquivo e desvios recorrentes]

## 4. Lacunas e Guia para a Fase 4
- **Pontos críticos para cruzar com rotas, telas, eventos e jobs na Fase 4:** [Listar]
- **Itens incertos (`⚠️ Incerto`) pendentes de esclarecimento:** [Listar]

# Fase 4 — Features & Fluxos Funcionais

## Objetivo
Identificar as funcionalidades (features) da aplicação, para que servem, por onde entram no sistema e como os componentes/classes se chamam ao longo da execução, conectando-as às entidades e regras de negócio da Fase 3 e gerando o entregável `.code-map/deliverables/04-features-fluxos.md`.

## Insumos Obrigatórios Antes de Iniciar
- Leia `.code-map/deliverables/03-dominio-e-regras.md` (entregável da Fase 3).
- Consulte `.code-map/deliverables/02-arquitetura-e-modulos.md` sempre que precisar confirmar módulos, camadas ou integrações/filas/jobs.

## Regras Específicas da Fase 4
- **Priorize a cadeia de chamadas relevante:** Rastreie a sequência de classes, métodos, funções, queries, eventos ou serviços que participam da lógica e dos efeitos colaterais da feature. Evite listar chamadas triviais sem valor diagnóstico (ex.: *getters/setters* simples, formatação trivial de string/data ou *logs* rotineiros).
- **Não duplique o catálogo da Fase 3:** Quando uma feature consultar ou alterar uma entidade ou aplicar uma regra já registrada em `03-dominio-e-regras.md`, referencie o nome da entidade/regra e explique o papel dela naquele fluxo.
- **Respeite a granularidade sequencial:** Mapeie **apenas 1 módulo por item de módulo** no sub-tracker, mantendo a leitura focada no contexto daquele módulo e suas chamadas diretas para outros módulos/serviços.
- **Evidência obrigatória:** Toda feature, rota/gatilho e chamada entre classes/métodos deve citar arquivo e símbolo (`Classe.metodo()` ou `funcao()`). Se houver resolução dinâmica, evento assíncrono não rastreado diretamente ou ramificação ambígua, marque como `⚠️ Incerto`.

---

## Como o Sub-tracker da Fase 4 é Montado
- O template `.code-map/trackers/04-features-fluxos.md` contém:
  1. Um item inicial (**4.1**) para **levantar pontos de entrada e inventário inicial de features** por módulo;
  2. Uma seção dinâmica com **1 item por módulo principal** identificado na Fase 2 (ex.: `4.2 — Features e fluxos do módulo [Nome do Módulo]`);
  3. Um item final para **consolidar e revisar** `.code-map/deliverables/04-features-fluxos.md`.
- Se o sub-tracker copiado ainda tiver marcadores de módulo pendentes de preenchimento a partir da Fase 2, substitua-os pelos módulos reais listados em `02-arquitetura-e-modulos.md` antes de avançar.

---

## Instruções por Tipo de Item do Sub-tracker

### Item 4.1 — Levantamento de pontos de entrada e inventário inicial de features
1. Localize rotas/endpoints HTTP, controllers/handlers, rotas/páginas de frontend (se no escopo), consumers/listeners de fila/eventos, comandos CLI e jobs/cron agendados.
2. Agrupe esses pontos de entrada por módulo e monte o **inventário inicial de features** (nome provisório/claro da feature, módulo principal e gatilho de entrada).
3. Atualize a seção **1. Inventário de Features e Pontos de Entrada** de `.code-map/deliverables/04-features-fluxos.md`.

### Itens de Módulo (ex.: 4.2, 4.3, ...) — Detalhamento de Features e Cadeia de Chamadas por Módulo
Para **apenas 1 módulo por passo**:
1. **Para que serve cada feature:** Defina o propósito funcional da feature (problema que resolve, ator/gatilho e resultado esperado).
2. **Rastreamento de chamadas entre classes/componentes:** Abra os arquivos de entrada do módulo (controller, handler, página, job, consumer) e siga a cadeia de chamadas até os serviços, casos de uso, repositórios, integrações externas, eventos ou persistência.
3. **Conexão com domínio e regras (Fase 3):** Indique quais entidades, estados/enums e regras de negócio da Fase 3 são lidos, validados ou alterados, além de efeitos colaterais (escrita em banco, fila, evento, chamada externa).
4. **Incertezas e complexidade:** Registre ramificações críticas, chamadas cross-module ou trechos onde o fluxo não ficou claro (`⚠️ Incerto`).
5. **Atualize o bloco do módulo** na seção **2. Features e Fluxos por Módulo** de `.code-map/deliverables/04-features-fluxos.md`.

### Item Final da Fase — Consolidar `04-features-fluxos.md`
1. Revise `.code-map/deliverables/04-features-fluxos.md` para verificar se todas as features do inventário (4.1) foram detalhadas na seção 2, se há placeholders vazios e se todas as afirmações têm evidência.
2. Preencha a seção **3. Fluxos Transversais, Integrações e Dependências Entre Módulos** com as interações mais importantes entre módulos, serviços externos e fluxos assíncronos.
3. Preencha a seção **4. Lacunas e Guia para a Fase 5** destacando features críticas, pontos cegos (`⚠️ Incerto`) e informações centrais para o mapa final da aplicação.

---

## Template do Entregável: `.code-map/deliverables/04-features-fluxos.md`

```markdown
# Fase 4 — Features & Fluxos Funcionais: [Nome do Projeto]

## 1. Inventário de Features e Pontos de Entrada
| Módulo | Feature | Ponto(s) de Entrada (Rota / Tela / Evento / Job) | Origem / Evidência |
| :--- | :--- | :--- | :--- |
| | | | |

## 2. Features e Fluxos por Módulo

### Módulo: `[Nome do Módulo]`

#### Feature: `[Nome da Feature]`
- **Para que serve:** [Objetivo funcional e resultado produzido]
- **Ponto de entrada:** `[gatilho / rota / método / evento]` (`[arquivo:linha_ou_simbolo]`)
- **Cadeia de chamadas (fluxo principal):**
  - `[ClasseA.metodoA()]` (`[arquivo]`) -> chama `[ClasseB.metodoB()]` (`[arquivo]`) -> [persiste / consulta / publica evento / chama externo]
- **Entidades, regras e efeitos colaterais:**
  - *Entidades e regras (ref. Fase 3):* [Listar entidades/regras envolvidas]
  - *Efeitos colaterais / Saída:* [Escrita, atualização de estado, fila, e-mail, resposta HTTP, etc.]
- **Pontos de atenção / Incertezas:** [Ramificações relevantes, acoplamento ou `⚠️ Incerto`]

## 3. Fluxos Transversais, Integrações e Dependências Entre Módulos
- **Interações relevantes entre módulos:** `[Módulo A]` -> `[Módulo B]` — [Como se comunicam e evidência]
- **Fluxos assíncronos / Jobs / Integrações externas:** [Resumo dos fluxos fora da requisição síncrona padrão]

## 4. Lacunas e Guia para a Fase 5
- **Resumo das funcionalidades críticas da aplicação:** [Destaque das features centrais]
- **Pontos incertos (`⚠️ Incerto`) e lacunas remanescentes:** [Listar]

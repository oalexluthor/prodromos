# Fase 5 — Consolidação & Mapa Final da Aplicação

## Objetivo
Unificar, cruzar e sintetizar os achados das Fases 1 a 4 em um documento executivo e técnico de referência rápida (`.code-map/deliverables/mapa-da-aplicacao.md`), resolvendo contradições entre fases, destacando onde moram as regras e os fluxos críticos, e consolidando lacunas e incertezas (`⚠️ Incerto`).

## Insumos Obrigatórios Antes de Iniciar
- Leia `.code-map/deliverables/01-stack-e-estrutura.md`
- Leia `.code-map/deliverables/02-arquitetura-e-modulos.md`
- Leia `.code-map/deliverables/03-dominio-e-regras.md`
- Leia `.code-map/deliverables/04-features-fluxos.md`

## Regras Específicas da Fase 5
- **Sintetize em vez de copiar e colar:** Não despeje tabelas brutas inteiras dos entregáveis anteriores sem curadoria. Consolide o essencial para entendimento rápido e faça remissão explícita aos arquivos `01`–`04` quando houver detalhamento granular.
- **Evite reler o repositório inteiro:** Use os entregáveis `01`–`04` como fonte primária. Só inspecione um arquivo de código-fonte pontual se encontrar contradição direta entre dois entregáveis ou precisar confirmar um detalhe crítico antes de fechar.
- **Preservabilidade de rastreio e incertezas:** Toda afirmação relevante deve manter a referência de evidência (arquivo, classe, rota ou entregável de origem). Nunca oculte pontos ambíguos — consolide-os explicitamente na seção de riscos e incertezas (`⚠️ Incerto`).

---

## Instruções por Item do Sub-tracker

### Item 5.1 — Visão executiva, stack e panorama arquitetural
1. Sintetize o propósito geral da aplicação, seu escopo funcional e a topologia observada (monólito, monorepo, backend + frontend, multi-serviço, etc.) a partir de `01-stack-e-estrutura.md` e `02-arquitetura-e-modulos.md`.
2. Consolide o resumo de **Stack & Infraestrutura** (linguagens predominantes, frameworks principais, versões declaradas, gerenciadores, banco/persistência e ambiente/containers).
3. Consolide o resumo de **Arquitetura & Módulos** (estilo arquitetural predominante, hibridismos, distorções arquiteturais observadas e tabela-resumo dos módulos principais e suas fronteiras).
4. Atualize as seções **1. Visão Executiva e Stack** e **2. Arquitetura e Módulos** de `.code-map/deliverables/mapa-da-aplicacao.md`.

### Item 5.2 — Domínio, regras de negócio, features e integrações
1. A partir de `03-dominio-e-regras.md`, consolide as convenções globais de dados, as entidades centrais do domínio, os relacionamentos críticos e o diagnóstico de **onde residem as regras de negócio** (e onde há desvios de camada).
2. A partir de `04-features-fluxos.md`, monte o catálogo consolidado das **Features e Fluxos Principais** por módulo (para que serve, ponto de entrada, cadeia principal de chamadas e entidades/regras acionadas).
3. Consolide o mapa de **Integrações Externas, Filas, Jobs e Fluxos Transversais** entre módulos.
4. Atualize as seções **3. Domínio, Dados e Regras de Negócio** e **4. Catálogo de Features, Fluxos e Integrações** de `.code-map/deliverables/mapa-da-aplicacao.md`.

### Item 5.3 — Riscos técnicos, lacunas (`⚠️ Incerto`) e guia de navegação
1. Reúna todas as incertezas (`⚠️ Incerto`), lacunas de leitura e pontos cegos acumulados ao longo das Fases 1 a 4, eliminando itens que já foram esclarecidos em fases posteriores.
2. Liste os principais **riscos arquiteturais e dívidas técnicas** observados com evidências (ex.: acoplamento elevado, regra de negócio em controller/banco, baixa superfície de testes, dependências sem versão fixa).
3. Crie um **Índice Rápido de Navegação** indicando ao leitor qual entregável (`01` a `04`) consultar para cada tipo de demanda (onboarding, alteração de regra, criação de feature, refatoração/auditoria).
4. Atualize as seções **5. Riscos Técnicos, Dívidas e Incertezas (`⚠️ Incerto`)** e **6. Guia Rápido de Consulta dos Entregáveis** de `.code-map/deliverables/mapa-da-aplicacao.md`.

### Item 5.F — Revisão final e fechamento do `mapa-da-aplicacao.md`
1. Revise todo o arquivo `.code-map/deliverables/mapa-da-aplicacao.md` para verificar consistência de nomes de módulos, entidades, features e caminhos citados nas fases anteriores.
2. Garanta que não restou nenhum placeholder genérico não preenchido e que todas as seções estão completas.
3. Confirme o encerramento da Fase 5 no sub-tracker e atualize o `tracker-mestre.md` como concluído.

---

## Template do Entregável: `.code-map/deliverables/mapa-da-aplicacao.md`

```markdown
# Mapa da Aplicação — [Nome do Projeto]

> **Documento consolidado de engenharia reversa e mapeamento de código.**
> Baseado nos entregáveis das Fases 1 a 4 em `.code-map/deliverables/`.

---

## 1. Visão Executiva e Stack
- **Propósito da aplicação:** [Resumo claro do que o sistema faz e quem/o que o utiliza]
- **Topologia:** [Repositório único / Monorepo / Backend + Frontend / Multi-serviço]
- **Stack principal:**
  - *Linguagens:* [Predominantes e secundárias]
  - *Frameworks & Runtimes:* [Principais frameworks e versões declaradas]
  - *Banco de Dados & Persistência:* [SGBD, ORM, migrations/DDL]
  - *Ambiente & Execução:* [Containers, entrypoints principais, gerenciadores]
- **Referência detalhada:** `.code-map/deliverables/01-stack-e-estrutura.md`

## 2. Arquitetura e Módulos
- **Estilo arquitetural predominante:** [Estilo observado]
- **Padrões híbridos / secundários:** [Combinações observadas]
- **Distorções e desvios arquiteturais relevantes:**
  - `[Distorção]` — [Impacto e evidência]
- **Mapa de módulos:**
| Módulo | Responsabilidade Principal | Fronteira / Acoplamento | Status |
| :--- | :--- | :--- | :--- |
| | | | `Claro` / `Híbrido` / `⚠️ Incerto` |
- **Referência detalhada:** `.code-map/deliverables/02-arquitetura-e-modulos.md`

## 3. Domínio, Dados e Regras de Negócio
- **Convenções globais de dados:** [PK/FK, timestamps/soft delete, moeda, enums/objetos de banco]
- **Entidades centrais e relacionamentos críticos:**
  - `[Entidade]` (`[Módulo]`): [Papel e principais ligações]
- **Onde residem as regras de negócio:** [Panorama de distribuição por camada/componente e desvios encontrados]
- **Referência detalhada:** `.code-map/deliverables/03-dominio-e-regras.md`

## 4. Catálogo de Features, Fluxos e Integrações
### Features por Módulo
| Módulo | Feature | Para que serve | Ponto de Entrada | Fluxo Principal (Cadeia Resumida) |
| :--- | :--- | :--- | :--- | :--- |
| | | | | |

### Fluxos Transversais, Jobs e Integrações Externas
- `[Fluxo / Job / Integração]` — [Como opera, módulos envolvidos e evidência]
- **Referência detalhada:** `.code-map/deliverables/04-features-fluxos.md`

## 5. Riscos Técnicos, Dívidas e Incertezas (`⚠️ Incerto`)
- **Riscos e dívidas técnicas observadas:**
  - `[Risco / Dívida]` — [Onde ocorre e evidência]
- **Pontos incertos (`⚠️ Incerto`) remanescentes:**
  - `[Item incerto]` — [Por que ficou em aberto e onde verificar no código]

## 6. Guia Rápido de Consulta dos Entregáveis
- **Precisa subir o ambiente, ver versões, scripts ou estrutura de pastas?** Consulte `01-stack-e-estrutura.md`.
- **Precisa entender camadas, limites entre módulos, testes ou estilo arquitetural?** Consulte `02-arquitetura-e-modulos.md`.
- **Precisa localizar tabelas, enums, relacionamentos ou onde mora uma regra de negócio?** Consulte `03-dominio-e-regras.md`.
- **Precisa rastrear um endpoint, tela, job ou sequência de chamadas entre classes?** Consulte `04-features-fluxos.md`.

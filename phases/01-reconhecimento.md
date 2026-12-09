# Fase 1 — Reconhecimento & Stack

## Objetivo
Levantar de forma factual e rastreável a estrutura de diretórios, linguagens, frameworks, versões declaradas, gerenciadores de pacotes, pontos de entrada e configurações de ambiente/infraestrutura da aplicação legada, gerando o entregável `.code-map/deliverables/01-stack-e-estrutura.md`.

## Regras Específicas da Fase 1
- **Não** inferir regras de negócio nem detalhar camadas internas nesta fase; registre apenas o que for evidente e anote dúvidas/hipóteses para a Fase 2.
- **Sempre** ignore pastas de dependências, build, cache, VCS e artefatos de análise:
  `node_modules`, `.git`, `.code-map`, `.reversa`, `_reversa_sdd`, `vendor`, `dist`, `build`, `out`, `target`, `bin`, `obj`, `coverage`, `__pycache__`, `.venv`, `venv`, `.cache`, `.next`, `.nuxt`.
- **Sempre** cite o arquivo ou caminho exato onde cada versão, pacote ou ponto de entrada foi observado.

---

## Instruções por Item do Sub-tracker

### Item 1.1 — Árvore de diretórios e topologia inicial
1. Liste a estrutura de pastas da aplicação respeitando a lista de exclusão.
2. Identifique se há subprojetos, serviços ou módulos de alto nível (ex.: `backend/`, `frontend/`, `api/`, `worker/`, `mobile/`, `shared/`).
3. Registre a topologia observada (ex.: repositório único, monorepo, backend e frontend separados) e atualize a seção **1. Topologia e Estrutura de Pastas** de `.code-map/deliverables/01-stack-e-estrutura.md`.

### Item 1.2 — Contagem de arquivos por extensão e linguagens
1. Conte os arquivos por extensão relevante (excluindo diretórios ignorados e arquivos gerados/locks irrelevantes para linguagem-fonte, ou anotando-os à parte se necessário).
2. Agrupe por linguagem e identifique linguagens predominantes vs. secundárias (ex.: C#, TypeScript, PHP, Java, Python, Go, SQL, HTML/CSS).
3. Atualize a seção **2. Linguagens (Contagem por Extensão)** de `.code-map/deliverables/01-stack-e-estrutura.md`.

### Item 1.3 — Manifestos, frameworks, bibliotecas, versões e gerenciadores
1. Localize e leia os manifestos e arquivos de dependências presentes no projeto, incluindo:
   - `package.json` (e lockfiles como `package-lock.json`, `pnpm-lock.yaml`, `yarn.lock` quando relevantes para confirmar gerenciador)
   - `requirements.txt`, `pyproject.toml`, `Pipfile`, `poetry.lock`
   - `pom.xml`, `build.gradle`, `build.gradle.kts`, `settings.gradle*`
   - `*.csproj`, `*.sln`, `Directory.Build.props`, `global.json`
   - `go.mod`
   - `composer.json`
   - `Gemfile`, `Cargo.toml`, `pubspec.yaml`
2. Extraia frameworks, bibliotecas principais, versões declaradas e gerenciadores de pacotes/runtimes. Se a versão vier de propriedade/variável/SDK externo e não estiver fixa no trecho lido, marque como `⚠️ Incerto` e aponte onde resolver.
3. Atualize a seção **3. Frameworks, Bibliotecas e Versões** de `.code-map/deliverables/01-stack-e-estrutura.md`.

### Item 1.4 — Pontos de entrada, scripts e ambiente/infraestrutura
1. Identifique arquivos de inicialização/entrypoints (ex.: `Program.cs`, `Startup.cs`, `main.py`, `app.py`, `manage.py`, `index.ts`, `main.ts`, `server.js`, `artisan`, `Application.java`, `main.go`).
2. Leia scripts de execução, build, teste e lint (ex.: seções `scripts` em `package.json`, `Makefile`, `Taskfile.yml`, pipelines CI/CD básicos se presentes).
3. Inspecione arquivos de ambiente e container (`Dockerfile`, `docker-compose*.yml`, `.env.example`, `appsettings*.json`) sem expor segredos reais (se houver `.env` com valores sensíveis, registre apenas nomes de chaves ou omita valores).
4. Atualize a seção **4. Pontos de Entrada, Scripts e Ambiente** de `.code-map/deliverables/01-stack-e-estrutura.md`.

### Item 1.5 — Consolidar entregável `01-stack-e-estrutura.md`
1. Revise todas as seções de `.code-map/deliverables/01-stack-e-estrutura.md` para garantir consistência, ausência de placeholders não preenchidos e rastreabilidade por caminho de arquivo.
2. Preencha a seção **5. Lacunas, Incertezas e Hipóteses para a Fase 2** com o que precisa ser verificado na leitura arquitetural.
3. Confirme que o arquivo está salvo e pronto para o fechamento da Fase 1.

---

## Template do Entregável: `.code-map/deliverables/01-stack-e-estrutura.md`

# Fase 1 — Reconhecimento & Stack: [Nome do Projeto]

## 1. Topologia e Estrutura de Pastas
- **Topologia observada:** [Repositório único / Monorepo / Backend + Frontend / Multi-serviço / ⚠️ Incerto]
- **Subprojetos / Pastas principais:** [Listar pastas-chave e papel aparente]
- **Árvore resumida:**
```text
[Árvore filtrada]

```

* **Evidências:** [Caminhos verificados]

## 2. Linguagens (Contagem por Extensão)

| Extensão | Linguagem | Qtd. Arquivos | Escopo / Observação | Evidência |
| --- | --- | --- | --- | --- |
|  |  |  |  |  |

* **Linguagem(ns) predominante(s):** [Preencher]
* **Linguagens secundárias / scripts / templates:** [Preencher]

## 3. Frameworks, Bibliotecas e Versões

| Camada / Escopo | Pacote / Framework / Runtime | Versão Declarada | Gerenciador | Manifesto / Fonte | Status |
| --- | --- | --- | --- | --- | --- |
|  |  |  |  |  | `Confirmado` / `⚠️ Incerto` |

## 4. Pontos de Entrada, Scripts e Ambiente

* **Entrypoints identificados:**
* `[caminho/arquivo]` — [Finalidade inicial observada]


* **Comandos / Scripts principais:**
* `[comando ou script]` — [Origem, ex.: `package.json`, `Makefile`]


* **Ambiente e Infraestrutura:**
* [Containers, serviços externos declarados no compose, arquivos de configuração/env]



## 5. Lacunas, Incertezas e Hipóteses para a Fase 2

* [Listar versões não resolvidas, dependências ocultas, suspeitas de monólito/microserviços/acoplamento e pontos que exigem leitura de código na Fase 2]

---

# Design — monetização e tiers do Zavik

Status: **direção registrada (27/12)** — consolidação das quatro rodadas de
estratégia de dezembro + as decisões já gravadas (`docs/design-data.md` para o
dataset Pro, gate do Brief). Este doc é **direção, não plano de execução**:
nada de codar feature paga nova antes do gate (§5).

## 0. Frase norte

> "Zavik should make AI agents more efficient, not make developers pay to
> access efficiency."

Tradução operacional: o **free resolve o problema** do desenvolvedor
individual — não o problema inteiro, e nunca menos que isso. Pago =
**frescor, volume e governança**. **Nunca capacidade essencial.**

## 1. Tiers

### Zavik Core — gratuito (MIT)

Superfície completa de hoje, **intocável** — é o motor de adoção:

- `detect` / `context` / `analyze` / `diagnose` / `env` / `run` / `up` /
  `audit` / `prepare` / `docker` / `license status` / `data status`;
- `audit` offline (origem, pin, wildcard, lockfile faltante, conflito de
  versões) + `--online` (hooks de instalação e conteúdo, downloads npm);
- `context --json` (briefing: runbook + entrypoints + riscos) — economia de
  tokens é **de graça**;
- `--fail-on` (gates de CI), `--sarif`, `--json` estável em todo comando;
- portas: `install.sh`, npm, crates.io, binários das Releases (linux
  x64/arm64, macOS arm64, Windows).

Enxugar o free pra forçar assinatura prejudica a adoção e viola a frase
norte — regra de teste: **se o free parar de resolver o problema do dev solo,
a linha foi violada.**

### Zavik Pro — assinatura individual

- **Hoje (pronto, só falta o Paddle):** `data update` — dataset assinado
  (Ed25519), GHSA recente + kill list exata de typosquats, atualização
  diária (`docs/design-data.md`).
- **Em validação (gate §5):** frescor de contexto — `zavik brief --update`
  e/ou Context Engine v1 **estático** (`--task` → seeds keyword → grafo de
  imports → packing sob budget de tokens → `--json` + relatório antes/
  depois). Sem LLM externa na v1; embedding local = discussão de peso/deps
  separada.
- **Candidato adotivo, não conversivo:** `savings` — relatório de economia
  medido com **mesmo escopo e mesmo tokenizer** (nunca prometer economia não
  medida). Free.

### Zavik Teams — futuro (fase server-side)

Políticas compartilhadas (evolução do `.zavik/policy.toml` versionado),
histórico de execuções, relatórios agregados, governança e permissões.
**Pré-condição:** times reais usando o Core. Sem usuário não se constrói.

### Zavik Enterprise — serviços

Integração corporativa, políticas customizadas, suporte prioritário.
**Não desenhar ainda** — é empacotamento de serviços sobre o que existir.

## 2. MIT: o trade-off consciente

O MIT é o mecanismo de adoção; qualquer um pode forkar (inclusive num SaaS
concorrente). Consequência: **o muro nunca pode ser o código.** O que o MIT
não entrega de graça:

1. **Dataset assinado e fresco.** Correção registrada (27/12): a assinatura
   Ed25519 prova **autenticidade e integridade** ("este dataset é meu e não
   foi alterado") — **não** impede um concorrente de criar outro dataset. O
   moat real é **qualidade, frescor, confiança acumulada e distribuição**,
   não a criptografia. Vende-se confiança, não selo.
2. **Serviço/administração** (Teams): "empresas dispostas a pagar pra
   administrar em escala".
3. **Marca + reputação** — auditoria de supply chain é produto de confiança.

Trocar de licença depois (BSL, dual license) com repo público = drama de
fork. **Decisão: mantém MIT e monetiza fora do código.**

## 3. Fronteira free/pro (contrato)

| Pago pode ser | Pago nunca é |
| --- | --- |
| Frescor (dataset, briefing atualizado) | Capacidade essencial (auditoria, diagnóstico, execução, contexto básico) |
| Volume (equipes, histórico, relatórios) | O que o free já entrega hoje |
| Governança (políticas, permissões) | Portas de distribuição (npm/crates/install.sh) |

## 4. Métricas das três provas (pré-monetização)

| Prova | Métrica | Fonte |
| --- | --- | --- |
| Instala | downloads npm/semana | dashboard npm (sinal já no ROADMAP como anti-typosquat) |
| Retém | downloads semanais recorrentes | idem |
| Economiza | antes/depois de tokens, mesmo escopo/tokenizador | `savings` (quando existir) |

## 5. Gate (inviolável até este parágrafo mudar)

1. Publicar **npm + crates.io** (founder — `cargo login` +
   `cargo publish --workspace`; `cd npm && npm publish`. Dry-run do fecho
   inteiro validado 7/7 em 26/10).
2. **Show HN** (copy fica em chat, nunca linka o PH).
3. **3-5 conversas de validação** ("pagaria por frescor de contexto /
   seleção por tarefa?").

→ resposta vira `docs/design-brief.md` (ou este §1 Pro revisado) → **aí sim**
codar, no Paddle week. Instalação/retenção/economia mensuráveis (§4) são a
régua pra decidir Teams.

## 6. Fora de escopo deste doc

- **Preços:** nunca neste repositório — vivem no site, na semana do Paddle
  MoR (sync de site/README/E2E purchase→mint→data segue pendente).
- Auto-update do binário cacheado (violaria "produto só propõe").
- Qualquer feature nova paga codada sem passar pelo §5.
